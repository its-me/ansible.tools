# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A small collection of Ansible playbooks for Debian/Ubuntu server administration. All playbooks target `hosts: all` and require privilege escalation (`become: true`). They depend on the `ansible.posix` collection (for the `mount` module) — no `requirements.yml` exists yet, so it must be installed manually: `ansible-galaxy collection install ansible.posix`.

See [README.md](README.md) for user-facing usage docs. This file is Claude-specific guidance.

## Running playbooks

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

## Playbooks

- **upgrade.yml** — Full APT upgrade with autoremove/autoclean. `gather_facts: false` since no facts are needed.
- **add-swap.yml** — Creates and persists a swap file. Idempotent: skips creation if the file exists, skips `swapon` if swap is already active (`ansible_swaptotal_mb == 0`). Adds an fstab entry via `ansible.posix.mount` for persistence across reboots.

## Conventions

- All playbooks are idempotent — safe to re-run.
- Use `changed_when` on `command` tasks to accurately reflect change state.
- `gather_facts` is disabled when no facts are needed for performance.

## License

MIT (see `LICENSE`).
