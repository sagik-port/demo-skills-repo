---
name: ai-prompt-library
description: Search, add, update, and version prompt templates stored in Port. Use when asked to "find a prompt", "search the prompt library", "add a new prompt", "save this prompt", "update prompt X", "list prompts for [use case]", "what prompts do we have for agents", "get the latest version of prompt Y", "who owns prompt Z", or any question about reusable prompt templates tracked in Port. Does NOT trigger for writing a new prompt from scratch without intent to store it.
tags: [ai, prompts, templates, library, port]
---

# AI prompt library

Search, add, and manage versioned prompt templates registered in Port.

## Routing

| User intent | Action |
|-------------|--------|
| "Find a prompt for X" | Step 1: search by use case |
| "Add this prompt" / "save this prompt" | Step 2: create flow |
| "Update prompt X" | Step 3: update flow |
| "List all prompts for [team/use case]" | Step 1 with no keyword filter |
| "Who owns prompt X?" | Step 1, return `owner` property |
| "What changed in prompt X?" | Fetch version history from `prompt_version` entities |

## Step 1 — Search

Call `list_entities` on the `prompt_template` blueprint.

Useful filters:
- `$title contains [keyword]` for name-based search
- `use_case = [value]` for category filter (e.g., `triage`, `summarization`, `classification`, `generation`)
- `model_family = [value]` to find prompts tuned for a specific model (e.g., `claude`, `gpt-4`, `gemini`)
- `owner = [team]` to filter by owning team

Return: title, use case, model family, owner, last updated, current version number.

If no results: offer to create a new prompt template (Step 2).

## Step 2 — Create

Gather from the user:
- **Title**: short, descriptive name (e.g., `incident-summary-v1`)
- **Use case**: one of `triage`, `summarization`, `classification`, `generation`, `evaluation`, `routing`, `other`
- **Model family**: the model this was written and tested for
- **Prompt body**: the full prompt text
- **Owner**: team or individual
- **Notes**: any context on when to use it or known limitations

Preview before writing:

```
Title:        [title]
Use case:     [use_case]
Model family: [model_family]
Owner:        [owner]
Version:      1
Notes:        [notes]
```

Ask: "Add to Port?" Then call `upsert_entity` on `prompt_template`.

Also create an initial `prompt_version` entity linked to this template with `version = 1` and the full prompt body.

## Step 3 — Update

1. Resolve the existing template via search (Step 1).
2. Ask what changed: prompt body, notes, model family, or owner.
3. Increment the version number.
4. Create a new `prompt_version` entity with the updated body and a `change_summary` (ask the user for one if not provided).
5. Update the `current_version` property on the parent `prompt_template` entity.

Confirm: "Updated to version [N]."

## Output

Everything in conversation. No file output unless the user asks to export the prompt body to a file.
