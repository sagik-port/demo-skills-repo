# Demo Skills Repo

A reference implementation of Claude Code skills and plugins, organized around AI platform workflows.

## What's here

### Skills

Individual operational workflows that can be invoked on demand. Each skill lives under `.claude/skills/<name>/`:

- `SKILL.md`: frontmatter (name, description, tags) plus step-by-step instructions
- `references/`: supporting docs the skill loads at runtime (optional)

Skills are invoked via `Skill` tool calls in Claude Code. The `description` field in the frontmatter is used for trigger matching.

### Plugins

Collections of related skills, MCPs, hooks, and configurations bundled into a cohesive operational system. Each plugin lives under `.claude/plugins/<name>/`:

- `PLUGIN.md`: metadata and overview
- `skills/`: bundled operational workflows
- `mcps/`: external service integrations
- `hooks/`: automation triggers (events, alerts, monitoring)
- `config/`: feature-specific settings
- `references/`: guides and documentation

## Skills in this repo

| Skill | What it does |
|-------|-------------|
| [`ai-agent-monitoring`](.claude/skills/ai-agent-monitoring/) | Surface health and drift signals for deployed AI agents in Port |
| [`ai-prompt-library`](.claude/skills/ai-prompt-library/) | Search, add, and version prompt templates stored in Port |
| [`ai-model-evaluation`](.claude/skills/ai-model-evaluation/) | Run structured evals on model outputs and log results |
| [`ai-cost-analysis`](.claude/skills/ai-cost-analysis/) | Query and break down AI token spend by team, model, and use case |
| [`ai-incident-triage`](.claude/skills/ai-incident-triage/) | Triage AI-related production incidents using Port's catalog and runbooks |

## Plugins in this repo

| Plugin | What it does |
|--------|-------------|
| [`mooc`](.claude/plugins/mooc/) | Modular Orchestrated Operations Center — bundled AI platform operational tools including cost analysis, incident triage, agent monitoring, and prompt management |

## Folder structure

```
.claude/
  skills/                          # standalone skills
    <skill-name>/
      SKILL.md                     # required: frontmatter + instructions
      references/                  # optional: supporting docs
        <topic>.md
  
  plugins/                         # bundled skill/MCP/hook packages
    <plugin-name>/
      PLUGIN.md                    # required: metadata + overview
      skills/                      # optional: bundled skills
        README.md
        <skill-name>/
          SKILL.md
          references/
      mcps/                        # optional: external service integrations
        README.md
        <service>.json
      hooks/                       # optional: automation triggers
        README.md
        <hook-name>.json
      config/                      # optional: settings & thresholds
        <feature>.json
      references/                  # optional: guides & docs
        <topic>.md
```

## Adding a skill

1. Create `.claude/skills/<your-skill-name>/SKILL.md`.
2. Fill in the frontmatter (`name`, `description`, `tags`).
3. Write the instructions. Step-by-step, table-driven where possible.
4. Add reference files under `references/` if needed.
5. Open a PR. The skill is active once merged to `main`.

## Adding a plugin

1. Create `.claude/plugins/<your-plugin-name>/PLUGIN.md` with metadata and overview.
2. Organize bundled components:
   - Skills under `skills/` (optional)
   - MCPs under `mcps/` (optional)
   - Hooks under `hooks/` (optional)
   - Config files under `config/` (optional)
   - Docs under `references/` (optional)
3. See [Plugin Architecture](./claude/plugins/mooc/references/PLUGIN-ARCHITECTURE.md) for best practices.
4. Open a PR. The plugin is active once merged to `main`.
