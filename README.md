# vps_baseline

**A safe baseline for a fresh Debian/Ubuntu VPS, as an Ansible role.**

It covers the first-hour checklist everyone does by hand: key-only SSH, a firewall with an allow-list, BBR, automatic security updates, a capped journal, and optionally fail2ban. It is careful about the one thing that matters most when hardening a remote machine: **not locking you out.**

---

## What it does

| Area | Result |
|---|---|
| SSH | Password and keyboard-interactive login off, root by key only, `MaxAuthTries 4`, X11 off. Applied as `sshd_config.d/00-vps-baseline.conf`, so it wins over provider files such as `50-cloud-init.conf`. |
| Firewall | ufw: inbound denied by default, outbound allowed. SSH from anywhere, or only from your addresses. Plus your own rules. |
| Network | BBR congestion control + `fq` qdisc, the module loaded at boot. Optional extra sysctl. |
| Updates | `unattended-upgrades` daily, optional automatic reboot at a set time, old kernels cleaned up. |
| System | Time zone, journal capped at 500 MB by default. |
| fail2ban | Optional SSH jail on the systemd backend. Your admin addresses are never banned. |

## Lockout guards

Hardening a server over SSH is the classic way to lose access to it. The role checks before it acts:

1. **No key, no password lockout.** Before password login is turned off, the role reads the admin user's `authorized_keys`. If there is no key in it, the run stops with an explanation instead of locking you out.
2. **Every sshd change is validated** with `sshd -t` before it is written, and the full configuration is checked again afterwards. A broken config never reaches the running daemon.
3. **SSH is allowed in the firewall before the firewall is enabled.** When you restrict SSH to your addresses, the "from anywhere" rule is removed only after the restricted rules exist.
4. **Socket activation aware.** On Ubuntu 24.04, `ssh.service` may be idle until the next connection. The role reloads sshd only when it is running; otherwise the new settings apply on the next connection.

Still: run with `--check --diff` first, keep an open session while you apply it, and know where your provider's web console is.

## Usage

```yaml
# requirements.yml
roles:
  - name: layer9ops.vps_baseline
    src: https://github.com/layer9ops/ansible-role-vps-baseline
    version: main
collections:
  - name: community.general
  - name: ansible.posix
```

```bash
ansible-galaxy install -r requirements.yml
```

```yaml
# site.yml
- name: Baseline for all servers
  hosts: servers
  become: true
  vars:
    vps_baseline_authorized_keys:
      - "{{ lookup('ansible.builtin.file', '~/.ssh/id_ed25519.pub') }}"
    vps_baseline_ssh_allow_from:
      - 203.0.113.250            # your office / home IP
    vps_baseline_firewall_rules:
      - { port: 80, comment: http }
      - { port: 443, comment: https }
  roles:
    - role: layer9ops.vps_baseline
```

```bash
ansible-playbook -i inventory.ini site.yml --check --diff   # see what would change
ansible-playbook -i inventory.ini site.yml
```

Run only one part with tags: `--tags ssh`, `firewall`, `sysctl`, `updates`, `system`, `fail2ban`.

Full examples: [`examples/`](examples/).

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `vps_baseline_admin_user` | `root` | User you log in as; must have a key before passwords go off |
| `vps_baseline_authorized_keys` | `[]` | Public keys to add for that user |
| `vps_baseline_ssh_port` | `22` | SSH port (see limitations) |
| `vps_baseline_ssh_password_auth` | `false` | Allow password login |
| `vps_baseline_ssh_root_login` | `prohibit-password` | `yes` / `prohibit-password` / `no` |
| `vps_baseline_ssh_max_auth_tries` | `4` | |
| `vps_baseline_ssh_allow_from` | `[]` | Addresses or networks allowed to SSH; empty = anywhere |
| `vps_baseline_firewall` | `true` | Manage ufw at all |
| `vps_baseline_firewall_rules` | `[]` | `{port, proto=tcp, from=any, rule=allow, comment}` |
| `vps_baseline_bbr` | `true` | BBR + fq |
| `vps_baseline_sysctl_extra` | `{}` | Any other sysctl key/value |
| `vps_baseline_unattended_upgrades` | `true` | Daily security updates |
| `vps_baseline_auto_reboot` | `false` | Reboot when an update requires it |
| `vps_baseline_auto_reboot_time` | `"04:30"` | |
| `vps_baseline_timezone` | `Etc/UTC` | |
| `vps_baseline_journald_max_use` | `500M` | |
| `vps_baseline_fail2ban` | `false` | SSH jail |
| `vps_baseline_fail2ban_maxretry` / `_bantime` | `5` / `1h` | |

## Tested how

CI applies the role to **real Ubuntu 22.04 and 24.04 virtual machines** (the GitHub runners themselves), not to containers, so systemd, sshd and ufw behave as on a real server. On every push it:

- lints with `yamllint` and `ansible-lint`;
- applies the role, then applies it **again and requires zero changes** (idempotence);
- checks the result: effective sshd settings (`sshd -T`), ufw policy and rules, BBR, unattended-upgrades, fail2ban, the installed key;
- runs the role for a user **without** keys and requires the lockout guard to stop it.

## Limitations

- Debian/Ubuntu only (apt, ufw).
- **Changing the SSH port on Ubuntu 24.04+:** with socket activation the listening port comes from `ssh.socket`, not `sshd_config`. Change it there as well, or keep 22 and restrict by address instead.
- **Docker and ufw:** ports published by Docker (`-p 8080:80`) bypass ufw, because Docker writes its own iptables rules. Bind published ports to `127.0.0.1`, or use host networking, so ufw applies.

## License

MIT
