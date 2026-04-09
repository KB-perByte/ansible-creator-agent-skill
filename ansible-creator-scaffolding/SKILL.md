---
name: ansible-creator-scaffolding
description: >-
  Scaffolds Ansible collections, playbook projects, execution environments, and
  adds plugins or dev/CI resources using ansible-creator conventions. Use when
  creating or extending Ansible content, mentioning ansible-creator, FQCN
  layout, execution environments, collection skeletons, playbook projects,
  devcontainers, or matching official Ansible tooling layouts.
---

# Ansible scaffolding (ansible-creator)

## Default workflow

1. **Prefer the real tool** when the user wants files on disk: run `ansible-creator` (installed via pip/uv) instead of inventing directory trees from memory. Generated layouts match tests and downstream tooling (VS Code Ansible extension, dev tools).
2. **Discover flags at runtime** with `ansible-creator schema` (JSON). Use that output when unsure about option names or defaults.
3. **Programmatic use** (Python ecosystem): `from ansible_creator.api import V1` — `schema()`, `schema_for("init", "collection")`, `run("init", "collection", collection="ns.name", init_path="...")`. Treat as Ansible-internal API, not a end-user stability contract beyond CLI parity.

## Commands (CLI)

Top-level subcommands: `init`, `add`, `schema`.

### `init` — project types

| Project | Command shape | Notes |
|---------|---------------|--------|
| Collection | `ansible-creator init collection <namespace.name> [path]` | Also copies common dev resources; includes sample role skeleton. |
| Playbook project | `ansible-creator init playbook <namespace.name> [path]` | Adjacent collection name is required (FQCN format). |
| Execution environment | `ansible-creator init execution_env [path]` | EE definition + CI; see `--ee-*` flags and config file options in [reference.md](reference.md). |

**Collection init path rule:** If `path` ends with `collections/ansible_collections`, the tool appends `namespace/collection_name` automatically.

**Overwrite behavior:** Prefer `--overwrite` for replacing files. `--force` on init is deprecated (still removes a non-empty dir when combined with empty-after-delete semantics in code paths — steer users to `--overwrite` for `add`).

### `add` — extend existing trees

**Content type** `resource`:

| Resource | Purpose |
|----------|---------|
| `ai` | AI agent helper files |
| `devcontainer` | Dev Container config (`--image` default `auto`) |
| `devfile` | OpenShift Dev Spaces / devfile |
| `ee-ci` | EE build CI (GitHub Actions or GitLab: `--scm-provider`) |
| `execution-environment` | Sample `execution-environment.yml` |
| `play-argspec` | Example playbook argspec / inventory pieces |
| `role` | New role under a collection (`role_name` + collection root path) |

**Content type** `plugin` — types: `action`, `filter`, `lookup`, `module`, `test`. Requires collection root with `galaxy.yml` unless API sets `skip_collection_check`.

Shape: `ansible-creator add resource <type> [path]` or `ansible-creator add plugin <type> <plugin_name> [path]`.

### `schema`

`ansible-creator schema` prints the full argparse-derived JSON schema for integrations.

## What `init` bundles (common resources)

For **collection** and **playbook** projects, templates include common resources such as devcontainer, devfile, gitignore, vscode recommendations, and AI helper files. **Collection** init also adds the shared sample **role** resource. **execution_env** init uses `execution_env_project` plus `common.ee-ci`.

## Agent decisions

- **New collection or playbook repo** → `init` with valid FQCN; do not hand-author `galaxy.yml` layout if the user wants standard tooling.
- **New EE repo** → `init execution_env`; customize via `--ee-config-file` or flags (see reference).
- **Add CI for EE** → `add resource ee-ci` with correct `--scm-provider`.
- **New module/plugin in existing collection** → `add plugin`; ensure working directory is collection root.
- **Validate names** before running: FQCN rules in [reference.md](reference.md).

## Additional resources

- [reference.md](reference.md) — FQCN validation, EE collection strings, Git URL collections, API notes
- Upstream docs: https://ansible.readthedocs.io/projects/creator/
