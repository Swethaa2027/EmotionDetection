---
description: Start a task in an isolated git worktree + branch (never work on main)
---

Set up an isolated workspace for the task described in $ARGUMENTS, following the
required workflow in CLAUDE.md.

1. Pick a short, descriptive branch name based on the task (e.g.
   `feat/<thing>`, `fix/<thing>`).
2. Create a worktree off `main`:
   ```bash
   git worktree add ../EmotionDetection-<branch-slug> -b <branch-name>
   ```
3. Confirm the worktree path and branch, then do all subsequent work there.

Do NOT make changes directly on `main`. When the work is ready, use
`/open-pr` to deliver it.
