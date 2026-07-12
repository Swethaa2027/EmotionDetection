---
description: Run the full emotion-detection data pipeline
---

Run the end-to-end data pipeline and report results.

1. If `.venv` is missing, run `make setup` first.
2. Verify Kaggle credentials exist at `~/.kaggle/kaggle.json` (the download step
   fails without them). If missing, stop and tell the user how to add them.
3. Run the pipeline:
   ```bash
   make run
   ```
4. Summarize what each step produced (download → process → split → visualize)
   and surface any skipped images or errors from the output.

Note: the final visualize step opens a blocking matplotlib window. If running
non-interactively, mention that it may hang and suggest switching to
`plt.savefig`.
