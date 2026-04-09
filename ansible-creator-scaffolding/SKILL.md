---
name: ansible-creator-scaffolding
description: >-
  Specifies or runs ansible-creator (CLI/API) to scaffold new Ansible collection,
  playbook, or execution environment projects, or to add creator-defined
  resources (ai, devcontainer, devfile, ee-ci, execution-environment,
  play-argspec, role) or collection plugins (action, filter, lookup, module, test).
  Use only when the user clearly wants that tool’s generated skeletons, a new EE
  project, EE CI files from the tool, or plugin/resource stubs from the tool. Do
  not use for general playbook or role content edits, troubleshooting runs,
  ansible-lint or Galaxy publish, inventory-only work, Molecule content without
  add resource/plugin, AWX/AAP job configuration, or arbitrary YAML unless the user
  explicitly asks to scaffold using ansible-creator.
---

# Ansible scaffolding (ansible-creator)

## Guard rails — when this skill applies

**Apply this skill only if at least one is true:**

- The user names **ansible-creator** or asks for its **exact** scaffold outputs (collection / playbook / EE project layout, `add resource`, `add plugin`).
- The user asks for a **new** project skeleton that matches downstream Ansible dev tooling (devcontainer, devfile, sample EE definition, EE CI workflow as emitted by the tool).
- The user asks to **add** one of the supported **resource** or **plugin** types into an existing tree **via the tool**.

**Do not treat the following as ansible-creator work (avoid false positives):**

- Editing logic in existing playbooks, roles, or modules; variable naming; task ordering; Jinja fixes.
- Running or debugging `ansible-playbook`, `ansible-test`, `ansible-lint`, `molecule`, `ansible-galaxy collection publish`.
- Designing inventories, group_vars, host_vars, or connection plugins without a request to **scaffold** creator artifacts.
- Container or EE **runtime** questions unless the deliverable is **scaffolded** `execution-environment.yml` / EE CI **from ansible-creator**.
- Generic “create an Ansible project” if the user means a single playbook file or ad-hoc folder layout — **confirm** they want **ansible-creator** output before running the CLI.

**If intent is ambiguous:** ask one short question: *“Should I scaffold this with `ansible-creator` (official skeleton), or only edit files by hand?”*

## Preconditions before running the CLI

1. **`ansible-creator` is installed** (`pip install ansible-creator` or `uv tool install ansible-creator`). If missing, say so and install or give exact commands — do not fake scaffolded files from memory for “official” layouts.
2. **Classify the operation** (pick exactly one):
   - **New tree** → `init` + correct `project-type`.
   - **Augment existing directory** → `add resource …` or `add plugin …` (destination must **exist**).
   - **Inspect capabilities** → `ansible-creator schema` or `ansible-creator <subcommand> --help`.
3. **`init` targets:** Directory must not be an existing **file**. If the directory exists and is **non-empty**, conflicts require `--overwrite` (or interactive confirm where the tool allows); `--force` on `init` is **deprecated** — prefer `--overwrite`. With `--no-overwrite`, the tool errors if anything would be overwritten.
4. **`add resource` (except role) / `add resource devcontainer` etc.:** `path` must be an **existing** directory.
5. **`add plugin` and `add resource role`:** Target must be a **collection root** containing **`galaxy.yml`** (unless using the Python API with `skip_collection_check=True` for special cases — default CLI always validates).
6. **FQCN** for `init collection` and `init playbook`: must satisfy the rules in [reference.md](reference.md). Validate before invoking; do not pass invalid names to the CLI.

## Authoritative options and version skew

- **Complete per-subcommand option lists** (every flag, positional, default, and choice) are in [reference.md](reference.md).
- If the installed `ansible-creator` version might differ from this skill, run:
  - `ansible-creator schema` → machine-readable full CLI tree, or
  - `ansible-creator <command> --help` for the leaf command.
- Prefer **schema/help output** over guessing flag names.

## Workflow

1. Confirm the user wants **ansible-creator** scaffolding (guard rails above).
2. Map intent to **`init`** vs **`add`** and to the exact **project-type** / **resource-type** / **plugin-type** (see [reference.md](reference.md)).
3. Verify **preconditions** (paths, `galaxy.yml`, FQCN).
4. Build the CLI command with options from [reference.md](reference.md) or from `schema`/`--help`.
5. Run non-destructive commands first when exploring (`schema`, `--help`). For writes, use explicit `--overwrite` when replacing files; avoid relying on `--force` for `init`.

## Command routing (quick map)

| User goal | Command |
|-----------|---------|
| New collection repo | `init collection <namespace.name> [path]` |
| New playbook-style project + adjacent collection | `init playbook <namespace.name> [path]` |
| New EE project + EE CI | `init execution_env [path]` |
| Add devcontainer / devfile / AI helpers / sample EE file / play-argspec | `add resource <type> [path]` |
| Add EE CI only | `add resource ee-ci [path]` + `--scm-provider` |
| New role inside collection | `add resource role <role_name> [path]` |
| New plugin stub in collection | `add plugin <plugin-type> <plugin_name> [path]` |
| Integrations / discover all flags | `schema` |

## Global CLI options (most subcommands)

Nearly every leaf command accepts the **common** block: `--no-ansi` (`-na`), `--log-file` (`-lf`), `--log-level` (`-ll`), `--log-append` (`-la`), `--json`, `-v` / `--verbosity` (repeatable). Most `init`/`add` leaves also accept `--overwrite` (`-o`) and `--no-overwrite` (`-no`). Root: `--version`, `-h`. Details and defaults: [reference.md](reference.md).

## Python API (ecosystem only)

`from ansible_creator.api import V1` — `schema()`, `schema_for(...)`, `run(...)`. Do not pass kwargs that duplicate the command path (`subcommand`, `project`, `type`, etc.). See [reference.md](reference.md).

## Additional resources

- [reference.md](reference.md) — full option matrix, EE config keys, FQCN, API notes, deprecations
- https://ansible.readthedocs.io/projects/creator/
