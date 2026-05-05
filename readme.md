# agentbella

The governing layer for Chad's office.

This repo is **not** the whole office.
It is the canon engine that helps Bela, Claude Code, and Codex work from the same structure, truth hierarchy, and handoff rules.

## Purpose

Use this repo to define:
- the office architecture
- the truth hierarchy
- cross-model operating rules
- templates for new drawers, projects, and dashboards
- lightweight audit and onboarding standards

Use the local office filesystem for:
- live business drawers
- client work
- assets
- working documents
- sensitive operational material that should not become repo clutter

## Core principle

**GitHub is the control plane, not the second office.**

## Start here

1. Read `docs/office-architecture.md`
2. Read `docs/truth-hierarchy.md`
3. Read `docs/onboarding.md`
4. Read `core/directives/CROSS_MODEL_HANDOFF.md`
5. Use templates from `core/templates/`
6. Check `core/dashboard/OPERATOR_DASHBOARD.md` for the current executive view

## Repo map

```text
docs/          -> human-readable system design and onboarding
core/          -> directives, templates, schemas, audits
adapters/      -> model-specific usage notes for Bela / Claude Code / Codex
core/dashboard/-> current dashboard and seeded registry views
```
