# Parity Tracking

Baseline measured against a local 31-role Arch/CachyOS workstation playbook (`playbooks/workstation.yml`).

| Version | `ok` | `changed` | `skipped` | `failed` | Notes |
|---|---:|---:|---:|---:|---|
| `v0.2.0` | 74 | 16 | 59 | 0 | Missing `assert`, `meta`, `get_url`, `unarchive`, `npm`, `group`, `user`, `authorized_key`, `include_tasks`, `replace`, `\| dirname`, dynamic `results` loops |
| `v0.3.0` | 121 | 16 | 50 | 0 | Added `\| dirname`, list-var `pacman`, `results` loops, `meta`, `assert`, `get_url`, `unarchive`, `npm`, `group`, `user`, `authorized_key`, `include_tasks`, literal `replace` |
| `v0.4.0` | 125 | 14 | 48 | 0 | Added real `/etc/os-release`, `uname -m`, `id -u`/`-g` facts, `default()` base resolution, and `check_mode: false` command probes registering `.rc` and `.stdout` |
| `v0.5.0` | 135 | 14 | 38 | 0 | Added `argv:` list execution for `ansible.builtin.command`, unlocking 10 read-only version/binary probes and downstream asserts in check mode |
| `v0.6.0` | 140 | 14 | 33 | 0 | Added `changed_when: false` read-only command probe mode (scoped to `ansible.builtin.command`) and `item.item` alias for `<reg>.results` loops |
| `v0.7.0` | 143 | 11 | 33 | 0 | Fixed `systemd` real `is-enabled`/`is-active` checks, added `regex_replace` suffix stripping, `default(x, true)`, `stat.path`/`stat.islnk`, and unreadable-file check in `copy` |
| `v0.8.0` | 143 | 10 | 34 | 0 | Added pure-Blood `regex` engine for `ansible.builtin.replace`, `{% for %}` blocks, `\| quote`, ternary expressions, and root-only parent-dir guard in `copy` |
| `v0.9.0` | 143 | 10 | 34 | 0 | Added `--skip-tags`, `-e/--extra-vars`, and loop `item` template rendering; verified all 10 `changed (check)` lines match real host drift |
| `v1.0.0` | 137 | 10 | 39 | 0 | Deep architecture refactor: official pure-Blood `yaml` 1.2.2 package, `HostEffects` two-adapter seam (`LiveHostEffects` / `FakeHostEffects`), `RoleState`, unified `eval.blood` with real `version_compare`, `TaskOutcome` dispatcher, zero sentinel keys, `-e` fix |
