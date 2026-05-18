# Demo Skills Repo

A reference implementation of the Claude Code skills pattern, organized around AI platform workflows.

## What's here

Each skill lives under `.claude/skills/<name>/` and contains:

- `SKILL.md`: frontmatter (name, description, tags) plus step-by-step instructions
- `references/`: supporting docs the skill loads at runtime (optional)

Skills are invoked via `Skill` tool calls in Claude Code. The `description` field in the frontmatter is used for trigger matching, so it should be dense with realistic trigger phrases.

## Skills in this repo

| Skill | What it does |
|-------|-------------|
| [`ai-agent-monitoring`](.claude/skills/ai-agent-monitoring/) | Surface health and drift signals for deployed AI agents in Port |
| [`ai-prompt-library`](.claude/skills/ai-prompt-library/) | Search, add, and version prompt templates stored in Port |
| [`ai-model-evaluation`](.claude/skills/ai-model-evaluation/) | Run structured evals on model outputs and log results |
| [`ai-cost-analysis`](.claude/skills/ai-cost-analysis/) | Query and break down AI token spend by team, model, and use case |
| [`ai-incident-triage`](.claude/skills/ai-incident-triage/) | Triage AI-related production incidents using Port's catalog and runbooks |

## Skill structure

```
.claude/skills/
  <skill-name>/
    SKILL.md             # required: frontmatter + instructions
    references/          # optional: supporting docs loaded by the skill
      <topic>.md
```

## Adding a skill

1. Create `.claude/skills/<your-skill-name>/SKILL.md`.
2. Fill in the frontmatter (`name`, `description`, `tags`).
3. Write the instructions. Step-by-step, table-driven where possible.
4. Add reference files under `references/` if the skill needs supporting content.
5. Open a PR. The skill is active once merged to `main`.
