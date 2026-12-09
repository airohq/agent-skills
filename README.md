# agent-skills

Skills shared by the airohq repositories, in the
[Agent Skills](https://agentskills.io) format. Each repository installs a copy
with [APM](https://github.com/microsoft/apm), so the skills work in any coding
agent that reads `SKILL.md`.

| Skill | Use |
| --- | --- |
| [documentation-writer](skills/documentation-writer/SKILL.md) | Writing, editing, and reviewing a repository's documentation. |

## Install a skill in a repository

Name the skill and its version in the repository's `apm.yml`:

```yaml
targets:
  - agent-skills
dependencies:
  apm:
    - airohq/agent-skills/skills/documentation-writer#v0.2.0
```

Then install it. Use the APM version Dependabot runs, because newer versions
write a lock format that Dependabot cannot read:

```sh
uvx --from apm-cli==0.34.0 apm install
```

Commit `apm.yml`, `apm.lock.yaml` and `.agents/skills/`. For Claude Code, also
commit a link at `.claude/skills/<skill>` that points to
`../../.agents/skills/<skill>`.

Copy the rest of the setup from a repository that has it, such as
[connection-operator](https://github.com/airohq/connection-operator):

- The `apm` entry in `.github/dependabot.yml`.
- `.github/workflows/skills.yml`. It needs a write deploy key on the
  repository, stored as the Dependabot secret `SKILLS_PUSH_KEY`.
- The `apm-lock` hook in `.pre-commit-config.yaml`, and the script it runs,
  `.github/scripts/check-skills.py`.

## Update

Updates are automatic:

1. Every merge to `main` that changes a skill is a release. CI tags it with
   the next patch version, such as `v0.2.2`.
2. Dependabot opens a pull request in each repository that changes `apm.yml`
   and `apm.lock.yaml`.
3. The repository's Skills workflow installs the new version and pushes it to
   that pull request.

For a new minor or major version, push the tag by hand, such as
`git tag v0.3.0 && git push origin v0.3.0`. The next automatic tag continues
from it.

## Change a skill

Change it here, never in an installed copy: the next update overwrites local
edits, and the repository's `apm-lock` hook fails. Open a pull request with what you learned and in which repository.
Keep a skill free of rules that hold in one repository only. Documentation
rules of one repository belong in its `docs/AGENTS.md`, which the
documentation-writer skill tells the agent to read.
