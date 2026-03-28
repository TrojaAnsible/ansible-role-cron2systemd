# cron2systemd

Ansible role to convert crontab jobs to systemd timer and service unit pairs.

## Installation

Install globally to the user Ansible roles path:

```bash
# The role lives at:
~/.ansible/roles/cron2systemd/
```

Ansible resolves roles from `~/.ansible/roles/` by default, so no additional configuration is needed.

## Usage

Reference the role in your playbook:

```yaml
- hosts: myhost
  roles:
    - role: cron2systemd
```

Define jobs in `group_vars/cron.yaml` (or any vars file) in your project:

```yaml
cron2systemd_jobs:
  - name: my_backup
    description: "Daily backup at 03:00"
    user: peter
    command: "/opt/tools/backup.sh >> /opt/log/backup_$(date +%Y-%m).log 2>&1"
    on_calendar: "*-*-* 03:00:00"
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `cron2systemd_log_dir` | `/opt/log` | Log directory to ensure exists on target |
| `cron2systemd_prefix` | `ct_` | Prefix for systemd unit file names (e.g. `ct_myjob.service`) |
| `cron2systemd_jobs` | `[]` | List of job definitions (see schema below) |

## Job Schema

| Field | Required | Default | Description |
|---|---|---|---|
| `name` | yes | - | Systemd unit name (becomes `<prefix>name.service` + `<prefix>name.timer`) |
| `description` | yes | - | Human-readable description for the unit `Description=` |
| `user` | yes | - | User to run the service as |
| `command` | yes | - | Shell command to execute (supports redirects, subshells) |
| `on_calendar` | yes | - | systemd `OnCalendar=` expression |
| `working_directory` | no | - | Optional `WorkingDirectory=` for the service |
| `state` | no | `present` | `present` to create, `absent` to remove |
| `enabled` | no | `true` | Whether to enable and start the timer |

## Cron to systemd OnCalendar conversion

| Cron pattern | systemd OnCalendar |
|---|---|
| `MM HH * * *` | `*-*-* HH:MM:00` |
| `MM HH * * 0` | `Sun *-*-* HH:MM:00` |
| `MM HH * * 1-5` | `Mon..Fri *-*-* HH:MM:00` |
| `MM HH * * 1-6` | `Mon..Sat *-*-* HH:MM:00` |
| `MM HH * * 0,6` | `Sat,Sun *-*-* HH:MM:00` |
| `MM H1-H2 * * *` | `*-*-* H1..H2:MM:00` |
| `*/N HH * * *` | `*-*-* HH:00/N:00` |
| `*/N H1-H2 * * *` | `*-*-* H1..H2:00/N:00` |
| `*/30 * * * *` | `*-*-* *:00/30:00` |

## Notes

- Commands are wrapped in `/bin/sh -c "..."` so shell features like `$(date +%Y-%m)` work at runtime
- Timers use `Persistent=true` to catch missed runs after reboots (similar to anacron)
- The `$($DATE)` cron variable pattern must be rewritten as `$(date +%Y-%m)` in the command
- Target users (`user` field) must exist on the target host before running the role
