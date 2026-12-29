# Templates and Expressions

`bansible` evaluates `{{ expr }}` placeholders recursively (up to 4 passes).

## Built-in Facts

- `ansible_facts['user_dir']`
- `ansible_facts['user_id']`
- `ansible_facts['user_uid']`
- `ansible_facts['user_gid']`
- `ansible_facts['hostname']`
- `ansible_facts['os_family']` (detected from `/etc/os-release`)
- `ansible_facts['distribution']` (detected from `/etc/os-release`)
- `ansible_facts['architecture']` (detected from `uname -m`)

## Loop Variables

- `item`: scalar loop item
- `item.<field>`: field from a dict list item (for example `item.package`, `item.dest`)
- `item.stat.exists`: populated when looping over a registered `stat` result (`<reg>.results`)

## Filters

- `var | default(fallback)` and `var | default(fallback, true)`
- `var | regex_replace(pattern, replacement)` (anchored suffix and literal replacements)
- `var | quote` (POSIX shell single-quoting)
- `var | dirname` (returns parent directory path)

## Control Flow

- `{% for x in list_var %}...{% endfor %}`
- `{{ a if (cond) else b }}`
- `var | bool` (inside `when:`)
- `var | length > 0` (inside `when:`)

## Supported `when:` Forms

- Boolean literals: `true`, `false`
- Negation: `not <expr>`
- Truthy filter: `<var> | bool`
- Non-empty list check: `<var> | length > 0`
- String equality / inequality: `<lhs> == <rhs>`, `<lhs> != <rhs>`
- Bare variable lookup (`ansible_check_mode`, `<reg>.stat.exists`, etc.)
- Semantic version comparison: `<expr> is version_compare('<min>', '>=')`
