# EmotionDetection

A data-preparation pipeline for **facial-expression recognition**. It pulls the
[FER Challenge](https://www.kaggle.com/competitions/challenges-in-representation-learning-facial-expression-recognition-challenge)
dataset from Kaggle, standardizes the images, splits them into train/val/test,
and visualizes the class distribution — producing clean data ready for model
training.

## Pipeline

`main.py` runs four steps in order:

1. **Download** (`src/download_data.py`) — fetch + unzip the Kaggle dataset into `./facial_expression_dataset/`
2. **Process** (`src/data_processing.py`) — grayscale, EXIF-correct, resize to 48×48, autocontrast → `./processed_dataset/`
3. **Split** (`src/split.py`) — deterministic 70/15/15 train/val/test split → `./dataset_splits/`
4. **Visualize** (`src/visualize.py`) — plot the per-class image-count histogram

## Prerequisites

- Python 3.9+
- **Kaggle API credentials**: place `kaggle.json` at `~/.kaggle/kaggle.json` and
  `chmod 600 ~/.kaggle/kaggle.json`. Get it from your Kaggle account settings
  (see the [Kaggle API docs](https://www.kaggle.com/docs/api)). Without valid
  credentials the download step fails.

## Setup & run

Using `make` (recommended):

```bash
make setup   # create .venv and install dependencies
make run     # run the full pipeline
```

Or manually:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

> Note: step 4 opens a blocking matplotlib window. Run interactively, or edit
> `visualize.py` to `plt.savefig(...)` for headless use.

## Make targets

| Target | Description |
|--------|-------------|
| `make setup` | Create `.venv` and install `requirements.txt` |
| `make run` | Run the full pipeline (`main.py`) |
| `make lint` | Lint with `ruff` |
| `make clean` | Remove generated dataset dirs and Python caches |

## Contributing

All changes go through pull requests — see [CLAUDE.md](CLAUDE.md) for the
required worktree + PR workflow. `main` is merged only by the repo owner.

## License

See [LICENSE](LICENSE).
