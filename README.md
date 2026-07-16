# Demo Skills Repo

A reference implementation of Claude Code skills and plugins, organized around AI platform workflows.

## What's here

### Standalone Skills

Individual operational workflows that can be invoked on demand. Each skill lives under `.claude/skills/<name>/`:

- `SKILL.md`: frontmatter (name, description, tags) plus step-by-step instructions
- `references/`: supporting docs the skill loads at runtime (optional)

Skills are invoked directly via `/skill-name`. The `description` field in the frontmatter is used for trigger matching.

### Plugins

Collections of related skills, hooks, and MCP integrations bundled as reusable packages. Each plugin lives under `.claude/plugins/<name>/`:

- `.claude-plugin/plugin.json`: plugin metadata (name, description, version)
- `skills/`: bundled skills (invoked as `/plugin-name:skill-name`)
- `hooks/`: automation hooks (hooks.json)
- `.mcp.json`: MCP server integrations
- `README.md`: plugin documentation

Plugins are namespaced to prevent conflicts when multiple plugins define skills with the same name.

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
| [`ai-platform-ops`](.claude/plugins/ai-platform-ops/) | AI Platform Operations Center — bundled skills for managing agents, costs, incidents, and prompts with Port integration |

## Folder structure

```
.claude/
├── skills/                           # Standalone skills
│   └── <skill-name>/
│       ├── SKILL.md                  # Frontmatter + instructions
│       └── references/               # Optional supporting docs
│           └── <topic>.md
│
└── plugins/                          # Bundled skill/hook/MCP packages
    └── <plugin-name>/
        ├── .claude-plugin/
        │   └── plugin.json           # Plugin metadata (required)
        ├── skills/                   # Optional: bundled skills
        │   └── <skill-name>/
        │       ├── SKILL.md
        │       └── references/
        ├── hooks/
        │   └── hooks.json            # Optional: hook definitions
        ├── .mcp.json                 # Optional: MCP configs
        └── README.md                 # Plugin documentation
```

## Adding a skill

1. Create `.claude/skills/<your-skill-name>/SKILL.md`.
2. Fill in the frontmatter (`name`, `description`, `tags`).
3. Write the instructions. Step-by-step, table-driven where possible.
4. Add reference files under `references/` if needed.
5. Open a PR. The skill is active once merged to `main`.

## Adding a plugin

1. Create `.claude/plugins/<your-plugin-name>/.claude-plugin/plugin.json` with metadata.
2. Organize bundled components:
   - Skills: `.claude/plugins/<your-plugin-name>/skills/<skill-name>/SKILL.md`
   - Hooks: `.claude/plugins/<your-plugin-name>/hooks/hooks.json`
   - MCP: `.claude/plugins/<your-plugin-name>/.mcp.json`
3. Add `README.md` with installation and usage instructions.
4. Open a PR. The plugin is active once merged to `main`.

See [Claude Code plugin docs](https://code.claude.com/docs/en/plugins) for complete specifications.
