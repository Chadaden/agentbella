# Truth Hierarchy

## Principle

When two files disagree, the office must know which one wins.

## Recommended hierarchy

### Level 1 — Canon
Stable source-of-truth files.

Examples:
- active project register
- recent decisions log
- user/operator preferences
- routing rules
- formal directives
- machine-readable config maps

### Level 2 — Working memory
Current status and handoff context.

Examples:
- operator dashboard
- current sprint / current priorities
- open blockers
- active handoff summaries

### Level 3 — Review bench
Draft synthesis and temporary understanding.

Examples:
- intake notes
- audits
- office scans
- assumption lists

### Level 4 — Deliverables
Actual work product.

Examples:
- client files
- frontend code
- training content
- proposals

## Rule

Lower levels may summarize higher levels.
Lower levels may **not** silently replace higher levels.

## Anti-fragmentation rule

If a file starts behaving like canon, either:
1. promote it intentionally, or
2. move its durable content into canon and archive the draft.

