# Module Support Matrix

Status of Ansible modules implemented in `bansible` `v1.0.0`.

| Module | Status | Notes |
|---|---|---|
| `community.general.pacman` | Implemented | Single pkg, inline list, list variable, empty `[]` skip, `pacman -Q` idempotency |
| `community.general.npm` | Implemented | Global npm install via `npm list -g` check and `sudo npm install -g` |
| `ansible.builtin.file` | Implemented | `directory`, `file`, `absent` |
| `ansible.builtin.copy` | Implemented | `src`, `remote_src`, `content`, `dest`, `mode`, `cmp -s` idempotency |
| `ansible.builtin.template` | Implemented | Recursive `{{ expr }}` rendering, `--diff` markers |
| `ansible.builtin.stat` | Implemented | Registers `<var>.stat.{exists,path,islnk}` and per-loop `<var>.results` |
| `ansible.builtin.command` | Implemented | `cmd`, `argv`, `chdir`, `creates`, `check_mode: false` / `changed_when: false` probes registering `.rc` and `.stdout` |
| `ansible.builtin.systemd_service` / `systemd` | Implemented | Queries `is-enabled`/`is-active`, supports `daemon_reload`, `scope: user\|system`, `enabled`, `state` |
| `ansible.builtin.meta` | Implemented | `flush_handlers` runs pending role handlers immediately |
| `ansible.builtin.assert` | Implemented | Evaluates `that:` conditions with `eval_when` and prints `fail_msg` |
| `ansible.builtin.set_fact` | Implemented | Sets rendered key/value pairs in role variable map |
| `ansible.builtin.debug` | Implemented | Prints rendered `msg` |
| `ansible.builtin.get_url` | Implemented | Checks `dest` existence, downloads with `curl -fsSL` |
| `ansible.builtin.unarchive` | Implemented | Extracts `.tar.gz`/`.tgz`/`.tar.xz`/`.zip` into `dest` |
| `ansible.builtin.group` | Implemented | Checks `getent group`, creates with `sudo groupadd` |
| `ansible.builtin.user` | Implemented | Checks `id`, creates/updates with `sudo useradd`/`usermod` |
| `ansible.posix.authorized_key` | Implemented | Idempotently appends SSH public key to `~/.ssh/authorized_keys` |
| `ansible.builtin.include_tasks` | Implemented | Loads and executes a sibling task YAML file in the same role |
| `ansible.builtin.replace` | Implemented | Pure-Blood `regex` matcher (`Matcher.compile` / `find_bytes_at`) with literal fallback |

## Out of Scope

- Remote SSH transport and inventory plugins
- Ansible Vault encryption/decryption
- Full Python Jinja2 AST
- `ansible-lint`, `ansible-docsmith`, `ansible-mcp-server`
