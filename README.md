# Ansible Role: journald

An Ansible role to configure systemd-journald on Debian and Ubuntu systems. It writes a drop-in configuration file controlling the maximum disk space used by the journal and how long log entries are retained.

The role is tested against the latest Ubuntu LTS and Debian releases but may work with other Debian-derived distributions.

## Role Variables

See [`defaults/main.yaml`](defaults/main.yaml) for the full list of variables and their defaults. The most important ones are described below.

```yaml
journald_system_max_use: 200M
```

Maximum disk space the journal may use. Accepts systemd size suffixes (`K`, `M`, `G`, `T`). Defaults to `200M`.

```yaml
journald_max_retention_sec: 7776000
```

Maximum time to store journal entries, in seconds. Defaults to `7776000` (90 days). Set to `0` to disable time-based retention.

## Example Playbook

```yaml
- hosts: servers
  roles:
    - role: journald
      vars:
        journald_system_max_use: 500M
        journald_max_retention_sec: 2592000  # 30 days
```

# License

[MIT No Attribution](https://opensource.org/license/mit-0)

# Author

This Ansible role was created in 2025 by Eirik Nicolai Synnes and published as an Open Source project in 2026.

# Acknowledgements

This role uses Docker images created by Jeff Geerling for testing. The approach for developing this role, as well how to use GitHub Actions to manage it, is inspired by his work. You can find him on GitHub at https://github.com/geerlingguy.
