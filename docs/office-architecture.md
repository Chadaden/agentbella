# Office Architecture

## The model

The office has two layers:

### 1. Local office = operational reality
The filesystem holds the actual business drawers, assets, projects, and delivery work.

### 2. GitHub repo = governing layer
This repo holds the rules, templates, schemas, and handoff structures that keep agents aligned.

## Why this split exists

If the repo becomes a mirror of the whole office, truth fragments.
If the repo governs the office, truth strengthens.

## Operating shape

```text
                    Chad
                     |
              Operator dashboard
                     |
      -------------------------------------
      |                                   |
  Local office                        GitHub repo
  work reality                        governing layer
      |                                   |
  drawers / clients / assets          rules / templates / handoffs
  outputs / drafts / operations       schemas / audits / onboarding
```

## Design goals

- one shared operating language
- fewer ambiguous files
- faster onboarding for any model
- explicit source-of-truth hierarchy
- reviewable changes through git history

## What belongs in this repo

- truth hierarchy docs
- onboarding docs
- cross-model handoff rules
- dashboard templates
- drawer index templates
- audit checklists
- schemas for structured tracking

## What should not live here by default

- large client assets
- scattered business drafts
- temporary scratch work
- secrets
- a mirrored copy of the whole office

