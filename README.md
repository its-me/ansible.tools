# ansible tools

A small collection of standalone Ansible playbooks for Debian/Ubuntu server administration.

## Playbooks

- **upgrade.yml** — Full APT upgrade with autoremove/autoclean.
- **add-swap.yml** — Creates and persists a swap file, idempotently.

## Usage

```bash
ansible-playbook -i <inventory> upgrade.yml
ansible-playbook -i <inventory> add-swap.yml
```

Key variables can be overridden at runtime:

```bash
# upgrade.yml vars: upgrade, cache_time, autoremove, autoclean
ansible-playbook -i <inventory> upgrade.yml -e "upgrade=safe"

# add-swap.yml vars: swap_file_path, swap_file_size
ansible-playbook -i <inventory> add-swap.yml -e "swap_file_size=2G"
```

## License

MIT — see [LICENSE](LICENSE).
