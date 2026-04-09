# ansible-creator — full CLI reference for agents

Source of truth for a given install: `ansible-creator schema` and leaf `--help`. This document matches the argparse tree in upstream `ansible_creator.arg_parser`.

**Placement:** Common flags (`--no-ansi`, `--overwrite`, logging, `--json`, `-v`) are attached to **leaf** parsers (`init collection …`, `add resource devfile …`, etc.), not to the root parser before `init` or `add`.

## Root

| Option | Notes |
|--------|--------|
| `--version` | Print version and exit |
| `-h`, `--help` | Help |
| `command` | Required: `add`, `init`, `schema` |

---

## Shared argument groups

### Common (`_add_args_common`) — present on **schema**, **all** `init` leaves, **all** `add` leaves

| Long | Short | `dest` | Default | Notes |
|------|-------|--------|---------|--------|
| `--no-ansi` | `-na` | `no_ansi` | false | |
| `--log-file <file>` | `-lf` | `log_file` | `./ansible-creator.log` (cwd) | |
| `--log-level <level>` | `-ll` | `log_level` | `notset` | choices: `notset`, `debug`, `info`, `warning`, `error`, `critical` |
| `--log-append <bool>` | `-la` | `log_append` | `true` | choices: `true`, `false` |
| `--json` | — | `json` | false | JSON message output |
| `--verbosity` | `-v` | `verbose` | 0 | `count`, up to 3× |

### Init common (`_add_args_init_common`) — **init** leaves only

| Long | Short | `dest` | Default | Notes |
|------|-------|--------|---------|--------|
| `--force` | `-f` | `force` | false | **Deprecated**; prefer `--overwrite` |
| `--overwrite` | `-o` | `overwrite` | false | Overwrite conflicting files |
| `--no-overwrite` | `-no` | `no_overwrite` | false | Fail if anything would be overwritten |

### Add overwrite (`_add_overwrite`) — **all** `add` leaves

Same as `--overwrite` / `--no-overwrite` table above (`-o`, `-no`).

---

## `ansible-creator schema`

Arguments: **common only** (no init/add overwrite flags).

Output: JSON describing the full CLI (for tools/agents).

---

## `ansible-creator init collection`

| Argument | Positional metavar | Required | Default | Notes |
|----------|-------------------|----------|---------|--------|
| `collection` | `collection-name` | yes | — | FQCN `namespace.name` (validated) |
| `init_path` | `path` | no | `./` | Destination |

Plus: **common** + **init common**.

**Path rule:** If `init_path` ends with `collections/ansible_collections`, the tool appends `namespace/collection_name` under that path.

---

## `ansible-creator init playbook`

| Argument | Metavar | Required | Default | Notes |
|----------|---------|----------|---------|--------|
| `collection` | `collection-name` | yes | — | FQCN for **adjacent** collection |
| `init_path` | `path` | no | `./` | Playbook project destination |

Plus: **common** + **init common**.

---

## `ansible-creator init execution_env`

| Argument | Metavar | Required | Default | Notes |
|----------|---------|----------|---------|--------|
| `init_path` | `path` | no | — | EE project directory (optional positional) |

**Mutually exclusive (one or neither):**

| Long | `dest` | Notes |
|------|--------|--------|
| `--ee-config` JSON | `ee_config` | Inline JSON object |
| `--ee-config-file` FILE | `ee_config_file` | JSON or YAML file |

**Other options:**

| Long | `dest` | Default | Notes |
|------|--------|---------|--------|
| `--ee-base-image` | `base_image` | `quay.io/fedora/fedora:41` | |
| `--ee-collections` | `ee_collections` | `[]` | repeatable `append` |
| `--ee-python-deps` | `ee_python_deps` | `[]` | repeatable |
| `--ee-system-packages` | `ee_system_packages` | `[]` | repeatable |
| `--ee-name` | `ee_name` | `ansible_sample_ee` | EE image name/tag |
| `--ee-file-name` | `ee_file_name` | `execution-environment.yml` | must end with `.yml` or `.yaml` |
| `--registry-tls-verify` / `--no-registry-tls-verify` | `registry_tls_verify` | `None` (unset) | `BooleanOptionalAction`; overrides config when set |
| `--scm-provider` | `scm_provider` | `github` | choices: `github`, `gitlab` |

Plus: **common** + **init common**.

---

## `ansible-creator add resource …`

Subcommand chain: `add` → `resource` → `<resource-type>`.

### `add resource ai`

| Argument | Default | Notes |
|----------|---------|--------|
| `path` | `./` | Existing destination directory |

Plus: **overwrite** + **common**.

### `add resource devcontainer`

| Argument | Default | Notes |
|----------|---------|--------|
| `path` | `./` | |
| `--image` (`-i`) | `auto` | `dest`: `image` |

Plus: **overwrite** + **common**.

### `add resource devfile`

| Argument | Default |
|----------|---------|
| `path` | `./` |

Plus: **overwrite** + **common**.

### `add resource ee-ci`

| Argument | Default | Notes |
|----------|---------|--------|
| `path` | `./` | |
| `--scm-provider` | `github` | `github` \| `gitlab` |

Plus: **overwrite** + **common**.

### `add resource execution-environment`

| Argument | Default |
|----------|---------|
| `path` | `./` |

Plus: **overwrite** + **common**.

### `add resource play-argspec`

| Argument | Default |
|----------|---------|
| `path` | `./` |

Plus: **overwrite** + **common**.

### `add resource role`

| Argument | Required | Default | Notes |
|----------|----------|---------|--------|
| `role_name` | yes | — | |
| `path` | no | `./` | Collection root (`galaxy.yml` required) |

Plus: **overwrite** + **common**.

---

## `ansible-creator add plugin …`

Subcommand chain: `add` → `plugin` → `<plugin-type>`.

**Plugin types:** `action`, `filter`, `lookup`, `module`, `test`.

| Argument | Required | Default | Notes |
|----------|----------|---------|--------|
| `plugin_name` | yes | — | |
| `path` | no | `./` | Collection root (`galaxy.yml` required) |

Plus: **common** + **overwrite** (order in parser: common then overwrite then positionals for plugin parsers — functionally all available).

**Note:** In `Config`, `module` is stored as plugin type `modules` internally; CLI uses `module`.

---

## EE config file / JSON keys (`EEConfig`)

Allowed top-level keys (unknown keys error):

`ee_name`, `name` (alias for `ee_name`), `base_image`, `registry`, `registry_tls_verify`, `image_name`, `collections`, `python_deps`, `system_packages`, `additional_build_files`, `additional_build_steps`, `options`, `ansible_cfg`, `galaxy_servers`, `scm_servers`, `ee_file_name`.

- `registry` must be a **hostname** (no `://`).
- `collections` entries: dicts or strings coerced via `EECollection.from_dict`.

---

## FQCN validation (`init collection`, `init playbook`)

- Format: exactly `namespace.name` (one dot).
- Each part: `^[a-z0-9_]+$` and **must not** start with `_`.
- Each part length **> 2** characters.

---

## Deprecated legacy `init` syntax

Old style: `ansible-creator init` with `--project`, `--scm-org`, `--scm-project`, `--init-path`. Upstream may rewrite `sys.argv` and emit warnings. Prefer:

- `ansible-creator init collection <fqcn> [path]`
- `ansible-creator init playbook <fqcn> [path]`
- `ansible-creator init execution_env [path]`

---

## Python API `V1.run` kwargs

- Use only kwargs that map to **Config** fields or output fields documented in upstream `api.py` / `config.py`.
- **Never** pass routing keys also implied by the command path: e.g. `subcommand`, `project`, `type`, `resource_type`, `plugin_type`.
- For `add` in bare/temp dirs, API may set `skip_collection_check=True`; the **CLI** does not expose this — collection roots should contain `galaxy.yml`.

---

## Init bundle summary (templates)

- **collection:** `collection_project` + common resources + **common.role**.
- **playbook:** `playbook_project` + common resources (no extra common.role in the same way as collection — upstream uses `common_resources` tuple without appending role for playbook).
- **execution_env:** `execution_env_project` + `common.ee-ci` (CI paths filtered by `--scm-provider`).

For exact file lists, run the tool with `-vv` or inspect upstream `src/ansible_creator/resources/`.
