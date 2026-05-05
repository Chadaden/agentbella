# Cross-Model Handoff Contract

## Purpose

Keep Bela, Claude Code, and Codex aligned so work can move between models without context collapse.

## Shared rules

1. Read the governing docs first.
2. Prefer existing templates before inventing new formats.
3. Mark assumptions clearly.
4. Promote durable decisions into canonical memory, not scattered drafts.
5. Leave a paper trail after meaningful work.

## Handoff format

Every substantial handoff should state:

### 1. Objective
What was being attempted.

### 2. Current state
What is now true.

### 3. Changes made
Files, structures, or decisions changed.

### 4. Open questions
What still needs judgment.

### 5. Next action
The cleanest next step.

### 6. Confidence
High / Medium / Low with a short reason.

## Tooling posture

- deterministic transforms -> script if possible
- architecture / judgment -> stronger reasoning model
- cleanup / standardisation -> follow repo templates

## Anti-fumble rule

Do not create a new “master” file just because context feels messy.
First check whether the needed truth already has a canonical home.

