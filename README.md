# ansible-creator-agent-skill

Cursor Agent Skill that teaches an AI assistant how to scaffold and extend Ansible content the same way [ansible-creator](https://github.com/ansible/ansible-creator) does: when to run the tool, valid FQCN rules, which `init` / `add` commands exist, and how to discover parameters via `schema`.

This repository is **not** a fork of ansible-creator. It only holds markdown for agents. Install the CLI from PyPI when you need to generate files on disk.

## Install the skill (Cursor)

Copy or symlink the skill directory into your personal skills folder (create it if needed):

```bash
mkdir -p ~/.cursor/skills
cp -r ansible-creator-scaffolding ~/.cursor/skills/
```

Restart Cursor or reload skills so the agent can discover `ansible-creator-scaffolding`.

## Install ansible-creator (for actual scaffolding)

```bash
pip install ansible-creator
# or: uv tool install ansible-creator
```

If you are hacking on the **ansible-creator** Python repo itself, from that repo root:

```bash
uv run ansible-creator --version
uv run ansible-creator init collection mynamespace.mycollection /tmp/my-collection --overwrite --no-ansi
```

**Flag placement:** options such as `--no-ansi`, `--log-file`, and `--overwrite` are registered on each **leaf** subcommand (for example `init collection`), not before `init`. Use `ansible-creator init collection … [path] [options]`, not `ansible-creator -na init …`.

Official docs: [ansible-creator documentation](https://ansible.readthedocs.io/projects/creator/).

## Publish this repo to GitHub

1. **Fix GitHub CLI auth** (your token was reported invalid):

   ```bash
   gh auth login -h github.com
   ```

2. **Create the remote repository and push** (from this repo root):

   ```bash
   cd /path/to/ansible-creator-agent-skill
   gh repo create ansible-creator-agent-skill --public --source=. --remote=origin --push --description "Cursor agent skill for ansible-creator scaffolding workflows"
   ```

   If the repo already exists on GitHub empty:

   ```bash
   git remote add origin https://github.com/YOUR_USER/ansible-creator-agent-skill.git
   git push -u origin main
   ```

3. Optional: add topics on the GitHub repo page, for example `cursor`, `ansible`, `ansible-creator`, `agent-skill`.

This repository is **independent** of [ansible/ansible-creator](https://github.com/ansible/ansible-creator). To contribute changes to the CLI itself, use the Ansible project’s contribution process; this repo is only the Cursor skill markdown.

## Repository layout

| Path | Purpose |
|------|---------|
| `ansible-creator-scaffolding/SKILL.md` | Primary agent instructions |
| `ansible-creator-scaffolding/reference.md` | FQCN, EE strings, API, schema |

## License

Skill files in this repository are licensed under **Apache-2.0** (see [LICENSE](LICENSE)). Upstream **ansible-creator** is also Apache-2.0. Attribute the Ansible project when describing behavior derived from that tool.
