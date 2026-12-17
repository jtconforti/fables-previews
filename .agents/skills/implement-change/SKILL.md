---
name: implement-change
description: Implement a scoped code change while preserving active work and verifying platform behavior.
---

Read the brief and relevant owning code/tests. Inspect branch/SHA, git status, worktrees and open PR file overlap. Preserve unrelated edits and use an isolated branch/worktree where needed. Apply docs/agent-team/PROJECT.md's controls; do not substitute another org, engine or environment. Implement a coherent change and run verification proportionate to changed behavior plus existing mandatory checks. Never execute production/provider writes as a side effect of a local test. Hand QA a pinned snapshot and actual command/results, open limitations and reproduction steps.
