# API-SUPER-CENTER

Central repository for Team Tomorrow to track **how to access and use MCP/API services** in one place we control.

## What this repository is for

- Keep up-to-date integration notes for each provider/tool
- Standardize how we document endpoints, models, auth flow, and usage patterns
- Track non-secret setup details needed to get productive quickly

## Security rule (important)

Do **not** store API keys, tokens, or secrets in this repository.

Instead:

- Store secrets in a secure secrets manager or local environment
- Document only secret **references** (for example: `OPENAI_API_KEY`)
- Add setup steps for where and how teammates should provision secrets

## Repository structure

- `catalog/providers/` — one markdown file per API or MCP provider
- `catalog/templates/provider-template.md` — canonical template for new entries

## How to add a provider

1. Copy `catalog/templates/provider-template.md`
2. Save as `catalog/providers/<provider-name>.md`
3. Fill in access/auth/model/call examples (without secrets)
4. Include "Last verified" date and owner

## Current status

This repository now has a baseline structure for centralized API/MCP documentation and secret-safe usage tracking.
