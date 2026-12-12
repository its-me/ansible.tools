# ansible tools

A small collection of standalone Ansible playbooks for Debian/Ubuntu server administration.

## Playbooks

- **add-swap.yaml** — Creates and persists a swap file sized from RAM, idempotently.
- **rename-user.yaml** — Renames a user (default: `debian`), its group, home directory and sudo rights.
- **upgrade.yaml** — Safe APT upgrade with autoremove/autoclean, warning about packages kept back.

## Usage

```bash
ansible-playbook -i <inventory> add-swap.yaml
ansible-playbook -i <inventory> rename-user.yaml
ansible-playbook -i <inventory> upgrade.yaml
```

Key variables can be overridden at runtime:

```bash
# add-swap.yaml vars: swap_file_path, swap_file_size
ansible-playbook -i <inventory> add-swap.yaml -e "swap_file_size=2G"

# rename-user.yaml vars: old_username (default: debian),
# new_username (default: local user), temp_username
ansible-playbook -i <inventory> rename-user.yaml -e "new_username=<username>"

# upgrade.yaml vars: upgrade, cache_time, autoremove, autoclean
ansible-playbook -i <inventory> upgrade.yaml -e "upgrade=full"
```

## License

[GPL-3.0-or-later](LICENSE)
