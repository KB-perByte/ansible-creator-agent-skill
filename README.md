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

Official docs: [ansible-creator documentation](https://ansible.readthedocs.io/projects/creator/).

## Repository layout

| Path | Purpose |
|------|---------|
| `ansible-creator-scaffolding/SKILL.md` | Primary agent instructions |
| `ansible-creator-scaffolding/reference.md` | FQCN, EE strings, API, schema |

## License

Skill text is provided under the same terms as your use of Cursor; upstream **ansible-creator** is Apache-2.0. Attribute the Ansible project when redistributing derived tooling docs.
