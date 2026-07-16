# AI Assets Plugin

Asset management toolkit for organizing and evaluating AI models and prompts. Focus on proactive workflows: prompt management, version control, and quality evaluation.

## Skills

- `/ai-assets:ai-prompt-library` — Search, version, and manage prompt templates
- `/ai-assets:ai-model-evaluation` — Run structured evaluations and track model quality over time

## Installation

```bash
claude plugin install ai-assets
```

Or load locally:
```bash
claude --plugin-dir ./
```

## Use Cases

- **Prompt Management**: Maintain a centralized library of production prompts
- **Version Control**: Track prompt changes and rollback capabilities
- **Model Benchmarking**: Compare performance across model versions
- **Quality Tracking**: Monitor output quality trends over time
- **Compliance**: Audit and document all prompt and model changes

## Configuration

Requires Port API credentials in `.claude/settings.json`:

```json
{
  "credentials": {
    "port": {
      "client_id": "your-client-id",
      "client_secret": "your-client-secret"
    }
  }
}
```

## License

MIT
