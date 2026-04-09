# ansible-creator — reference for agents

## Fully qualified collection name (FQCN)

For `init collection` and `init playbook`, the collection argument must be `namespace.name`:

- Exactly one dot separating two segments.
- Each segment: lowercase letters, digits, underscores only; must **not** start with `_`.
- **Each segment longer than 2 characters** (namespace and name).

Invalid examples: `a.b` (too short), `My.Collection` (uppercase), `_ns.name` (leading underscore).

## Execution environment: collection strings

CLI: repeatable `--ee-collections`. Supported shapes:

1. `namespace.name`
2. `namespace.name:version` (version specifier)
3. `namespace.name:version:type:source` (type and Galaxy or other source URL)
4. Git-style: URL as name, optional version, trailing `:git` (see upstream `Init._parse_git_url_collection` for edge cases)

Do not pass both `--ee-config` and `--ee-config-file`.

**Base image:** Default in CLI is `quay.io/fedora/fedora:41`. Official Red Hat EE images are detected so scaffolded definitions use `microdnf` and omit redundant ansible-core/runner deps where appropriate.

**SCM for EE CI:** `--scm-provider` `github` (default) or `gitlab` on `init execution_env` and `add resource ee-ci`.

## Python API (V1)

```python
from ansible_creator.api import V1

api = V1(verbosity=1)
api.schema()
api.schema_for("init", "collection")
api.run("init", "collection", collection="testns.testcol", init_path="/tmp/out")
api.run("add", "resource", "devfile", path="/path/to/project")
```

- Unknown kwargs to `run()` raise `TypeError`.
- Do not pass routing keys that duplicate the command path (e.g. `subcommand`, `project`, `type`) as kwargs.

## Deprecated CLI patterns

Old `ansible-creator init --project collection ...` style is deprecated; use subcommands `init collection`, `init playbook`, `init execution_env`. The tool may rewrite argv and emit warnings.

## Constants agents may see in templates

Template globals can include dev container images, recommended VS Code extensions (`redhat.ansible`, etc.), and default EE base image — these come from `ansible_creator.constants.GLOBAL_TEMPLATE_VARS` in upstream source. Prefer re-running the tool over copying stale image tags from memory.
