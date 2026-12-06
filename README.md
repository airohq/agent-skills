# agent-skills

Skills shared by the airohq repositories, in the
[Agent Skills](https://agentskills.io) format. Each repository installs a copy
with the [`skills`](https://github.com/vercel-labs/skills) CLI, so the skills
work in any coding agent that reads `SKILL.md`.

| Skill | Use |
| --- | --- |
| [documentation-writer](skills/documentation-writer/SKILL.md) | Writing, editing, and reviewing a repository's documentation. |

## Install a skill in a repository

The repository is private. The CLI uses your Git credentials, so you need
read access.

```sh
npx skills add airohq/agent-skills --skill documentation-writer --agent claude-code --agent codex --yes
```

Commit what it writes: `.agents/skills/`, the `.claude/skills/` link, and
`skills-lock.json`, which records where each skill came from.

## Update

```sh
npx skills update --project --yes
```

Commit the result.

## Change a skill

Change it here, never in an installed copy: the next update overwrites local
edits. Open a pull request with what you learned and in which repository.
Keep a skill free of rules that hold in one repository only. Documentation
rules of one repository belong in its `docs/AGENTS.md`, which the
documentation-writer skill tells the agent to read.
