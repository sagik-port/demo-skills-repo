---
description: Search, add, update, and version prompt templates stored in Port. Use when asked to "find a prompt", "search the prompt library", "add a new prompt", "save this prompt", "update prompt X", "list prompts for [use case]", "what prompts do we have for agents", "get the latest version of prompt Y", "who owns prompt Z", or any question about reusable prompt templates tracked in Port.
tags: [ai, prompt, template, library, versioning, port]
---

# AI prompt library

Manage and version prompt templates for consistent, reusable prompts across agents.

## Step 1 — Understand the request

Ask or infer:
- **Action**: Search, retrieve, create, update, or list prompts?
- **Scope**: Search by use case (classification, summarization, etc.), team, or agent?
- **Version**: Latest, specific version, or draft?

## Step 2 — Search or retrieve prompts

To search:
1. Query Port's `prompt_template` entities with filters: `use_case`, `team`, `status` (draft/staging/production)
2. Return matching prompts with version, owner, created date, and description

To retrieve a specific prompt:
1. Get the entity by name/ID
2. Fetch all versions (if requested) or latest production version
3. Show diff between versions (if comparing two)

Example query:
```
GET /entities?blueprint=prompt_template&filters=use_case:classification,status:production
```

## Step 3 — Display results

For searches, show:

```
Prompt Library Search: "classification"
──────────────────────────────────────

📋 Classify GitHub Issues (v2.1.0 - production)
   Owner: @quality-team
   Use case: classification
   Last updated: 2025-12-15
   → Classify GitHub issues by priority, type, and assignee

📋 Classify Support Tickets (v1.5.2 - production)
   Owner: @support-team
   Use case: classification
   Last updated: 2025-12-10
   → Triage and classify incoming support tickets

📋 Classify Customer Feedback (v0.3.0 - staging)
   Owner: @product-team
   Use case: classification
   Last updated: 2025-12-05
   → Early draft; not yet production-ready
```

For detail view, show full prompt with metadata:

```
Prompt: Classify GitHub Issues (v2.1.0)
────────────────────────────────────────
Owner: @quality-team
Status: production
Created: 2025-10-20
Updated: 2025-12-15
Use case: classification

[Prompt text here]

Version history:
  v2.1.0 (current) — Bug fixes in instruction clarity
  v2.0.1 — Added support for custom labels
  v2.0.0 — Major revision for improved accuracy
```

## Step 4 — Create or update prompts

To create:
1. Propose the prompt with use case, owner, and description
2. Draft version (status=draft)
3. Save to Port: `POST /entities` with blueprint=prompt_template

To update:
1. Fetch the current version
2. Show the proposed changes
3. Create new version (increment minor/patch)
4. Mark as draft or staging

To promote to production:
1. Require team lead or quality review approval
2. Mark status=production
3. Notify all teams using this prompt

## Step 5 — Manage versions

- **Keep history**: All versions retained, not deleted
- **Rollback**: Can revert to any prior version
- **Breaking changes**: Major version bump signals incompatibility
- **Deprecation**: Mark old versions as deprecated; set sunset date

## Output

Search results, full prompt details, version history, or confirmation of create/update action.
