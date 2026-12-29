# bansible

A native [Blood](https://github.com/anomalyco/blood) port of a local Ansible playbook runner for fast, zero-Python workstation provisioning on Linux.

## Why

Running `ansible-playbook` for local workstation roles pays Python startup, module loading, and collection resolution overhead on every run. `bansible` compiles to a single native binary using only official pure Blood packages (`yaml` and `regex`), starts in ~2 ms, and drives your existing YAML playbooks and roles directly.

## Features

- Parses Ansible YAML playbooks, role `defaults/main.yml` (scalars, lists, and lists of dicts), `tasks/main.yml`, and `handlers/main.yml`.
- Recursive `{{ var }}` template rendering with `ansible_facts` (`user_dir`, `user_id`, `hostname`), `{{ item }}`, `{{ item.field }}`, and `| default(...)`.
- `when:` evaluation for `bool`, `not`, `length > 0`, `==`, `!=`, and `ansible_check_mode`.
- `loop:` expansion over inline lists, YAML lists, and dict lists.
- Handler execution via `notify:` at the end of each role when a notifying task changes state.
- Built-in modules:
  - `community.general.pacman` (scalar, inline list, empty list skip, `pacman -Q` idempotency)
  - `ansible.builtin.file` (`directory`, `file`, `absent`)
  - `ansible.builtin.copy` (`src`, `remote_src`, `content`, `dest`, `mode`)
  - `ansible.builtin.template` (`src`, `dest`, diff marker under `--diff`)
  - `ansible.builtin.stat` (registers `<var>.stat.exists`)
  - `ansible.builtin.command` (`cmd`, `chdir`, `creates`, check-mode safe)
  - `ansible.builtin.systemd_service` / `ansible.builtin.systemd` (`daemon_reload`, `scope: user|system`, `state`)
  - `ansible.builtin.set_fact`
  - `ansible.builtin.debug`

## Install

Requires the [Blood](https://github.com/anomalyco/blood) toolchain (0.0.26+).

```sh
git clone https://github.com/0x7C2f/bansible.git
cd bansible
blood test
blood check
blood build -o bansible
install -m 0755 bansible ~/.local/bin/bansible
```

## Usage

```sh
# List roles in a playbook
bansible --list-roles ~/setup/playbooks/workstation.yml

# List tasks for specific roles
bansible --list-tasks --tags blood_daemons ~/setup/playbooks/workstation.yml

# Dry-run with diff markers
bansible --check --diff --tags noctalia,firefox,kitty ~/setup/playbooks/workstation.yml

# Apply a role live
bansible --tags blood_daemons ~/setup/playbooks/workstation.yml
```

## Flags

| Flag | Description |
|---|---|
| `-C, --check` | Dry-run without making changes |
| `-D, --diff` | Show template change markers |
| `-t, --tags TAGS` | Comma-separated role tags to run |
| `--skip-tags TAGS` | Comma-separated role tags to skip |
| `-e, --extra-vars K=V` | Override a variable at runtime (repeatable) |
| `--list-roles` | List matching roles and exit |
| `--list-tasks` | List tasks inside matching roles and exit |
| `-V, --version` | Print version |
| `-h, --help` | Print help |

## Docs

See [docs/README.md](docs/README.md) for the module matrix, template/expression reference, and parity tracking.

## Scope

`bansible` targets local Linux workstation playbooks and does not aim to replace remote SSH transport, Ansible Vault, or the full Jinja2/Python collection ecosystem.

## License

MIT
