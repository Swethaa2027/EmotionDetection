---
description: Push the current branch and open a PR against main (never merge)
---

Deliver the current branch's work as a pull request, per CLAUDE.md.

1. Review the diff so the PR description is accurate:
   ```bash
   git status && git diff main...HEAD --stat
   ```
2. Ensure everything is committed on the task branch (not `main`).
3. Push and open the PR:
   ```bash
   git push -u origin <branch-name>
   gh pr create --base main --title "<concise title>" --body "<what & why>"
   ```
4. Report the PR URL.

Do NOT merge the PR. Do NOT push to `main`. Merging into `main` is the repo
owner's decision alone — leave the PR open for their review.
