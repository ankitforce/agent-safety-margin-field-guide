# Agent Safety Margin Field Guide

This repo accompanies the Substack article:

https://ankitkumar3514.substack.com/p/agent-safety-margin

It is a reusable kit for teams launching AI agents that need explicit boundaries around model capability, classifier behavior, entitlements, runtime access, and audit evidence.

Public repo:

https://github.com/ankitforce/agent-safety-margin-field-guide

## What You Can Use

- `docs/agent-safety-margin.md` - the core framework.
- `checklists/agent-safety-margin-checklist.md` - launch review checklist.
- `templates/model-entitlement-decision-record.md` - model access and effort-level decision template.
- `templates/jailbreak-severity-triage.md` - practical triage worksheet inspired by public jailbreak-severity framing.
- `schemas/agent-safety-margin-record.schema.json` - machine-readable launch record.
- `examples/agent-safety-margin-record.example.json` - filled example.
- `agent/tasks.md` - agent-readable tasks for applying the kit.

## What An Agent Can Do Here

An agent can read the manifest, apply the checklist to a proposed agent launch, draft a safety-margin record, and identify missing evidence before release.

The agent must not claim legal, regulatory, or security approval. It should produce a review draft for a human owner.

## Start Here

1. Read `docs/agent-safety-margin.md`.
2. Fill `templates/model-entitlement-decision-record.md`.
3. Run the checklist in `checklists/agent-safety-margin-checklist.md`.
4. Validate launch evidence against `schemas/agent-safety-margin-record.schema.json`.

## Intentionally Excluded

- Private draft URLs.
- Cookies, tokens, API keys, or account data.
- Vendor-internal policy assumptions.
- Raw private notes or local machine paths.
- Claims that any checklist alone makes an agent safe.
