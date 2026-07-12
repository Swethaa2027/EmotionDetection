# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

EmotionDetection is a **data-preparation pipeline** for facial-expression
recognition. It downloads the [FER Challenge](https://www.kaggle.com/competitions/challenges-in-representation-learning-facial-expression-recognition-challenge)
dataset from Kaggle, standardizes the images, splits them into train/val/test,
and visualizes the class distribution.

There is **no model training yet** — despite the repo name, the current scope is
the pipeline that produces clean, split image data ready for a model.

## Architecture

`main.py` orchestrates four steps, each a module under `src/`:

| Step | Module | Entry function | Produces |
|------|--------|----------------|----------|
| 1. Download | `src/download_data.py` | `pipeline(competition, download_dir)` | `./facial_expression_dataset/` (raw, unzipped) |
| 2. Process | `src/data_processing.py` | `process_images(input_dir, output_dir, img_size=(48,48))` | `./processed_dataset/` (grayscale, resized, autocontrast) |
| 3. Split | `src/split.py` | `split_dataset(input_dir, output_dir, 0.7/0.15/0.15)` | `./dataset_splits/{train,val,test}/<class>/` |
| 4. Visualize | `src/visualize.py` | `plot_emotion_histogram(data_dir)` | matplotlib window (`plt.show()`) |

Data flows strictly left-to-right; each step reads the previous step's output
directory. Class labels are encoded as **subdirectory names** and preserved
through every step.

## Commands

```bash
make setup     # create .venv and install requirements.txt
make run       # run the full pipeline (main.py)
make lint      # run the code checks (ruff)
make clean     # remove generated dataset dirs + caches
```

Without make:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

## Prerequisites

- **Python 3.9+**
- **Kaggle API credentials** at `~/.kaggle/kaggle.json` (chmod 600). The download
  step shells out to the `kaggle` CLI, so it fails without valid credentials.
  See https://www.kaggle.com/docs/api.

## Git & agent workflow (required)

These rules apply to **every agent and every change**, no exceptions:

- **Always work in a git worktree, never directly on `main`.** Create an
  isolated worktree + branch for the task and do all work there:
  ```bash
  git worktree add ../EmotionDetection-<short-task-name> -b <branch-name>
  ```
  Use a descriptive branch name (e.g. `feat/model-training`, `fix/split-seed`).
- **Deliver work as a pull request.** When the change is ready, push the branch
  and open a PR against `main` (`gh pr create`). Do **not** push to `main`
  directly and do **not** merge.
- **Only the human owner merges.** PRs merge into `main` **only when the user
  explicitly accepts them.** Agents must never run `git merge`, `gh pr merge`,
  or force-push to `main`. Leave the PR open for review.
- **Clean up** the worktree after the PR is opened or the branch is abandoned:
  `git worktree remove <path>`.

## Conventions

- **Standard library first.** Modules use `os`, `shutil`, `zipfile`, etc. and
  build paths with `os.path.join` — match that style; don't introduce `pathlib`
  or new dependencies without reason.
- **Directories are the interface.** Functions take input/output directory
  strings and create outputs with `os.makedirs(..., exist_ok=True)`. Keep
  functions pure with respect to their arguments — no hardcoded global paths.
- **Deterministic splits.** `split.py` seeds `random.seed(42)`. Preserve
  reproducibility if you touch splitting.
- **Fail loudly on real errors** (raise), but skip individual bad images with a
  warning (see `data_processing.process_images`).
- Progress is reported via `print` with emoji prefixes (✅ 📂 ⚠️). Stay
  consistent if adding steps.

## Gotchas

- The pipeline writes large generated dirs (`facial_expression_dataset/`,
  `processed_dataset/`, `dataset_splits/`) into the repo root. These are
  gitignored — **never commit dataset contents.**
- `visualize.plot_emotion_histogram` calls `plt.show()`, which **blocks** on a
  GUI window. In headless contexts it will hang or error; guard or swap to
  `plt.savefig` if running non-interactively.
- `requirements.txt` versions are pinned for Python 3.9. Bump deliberately.
