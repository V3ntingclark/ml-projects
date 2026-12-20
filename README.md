# ML Projects

Hands-on machine learning projects organized by type of learning. Every project is a self-contained folder with its own README, requirements, notebooks, and source code.

## Map

| Folder | What it covers | Status |
|--------|----------------|--------|
| [01-supervised](01-supervised) | Learning from labeled examples: classification and regression | Planned |
| [02-unsupervised](02-unsupervised) | Finding structure without labels: clustering, anomaly detection, dimensionality reduction | Planned |
| [03-deep-learning](03-deep-learning) | Neural networks: CNNs, LSTMs, autoencoders | Planned |
| [04-reinforcement-learning](04-reinforcement-learning) | Agents that learn by trial and reward | Planned |

## Projects

| # | Project | Track | Key technique | Result |
|---|---------|-------|---------------|--------|
| - | Coming soon | - | - | - |

## Repo layout

```
ml-projects/
├── README.md
├── .gitignore
├── 01-supervised/
├── 02-unsupervised/
├── 03-deep-learning/
├── 04-reinforcement-learning/
├── shared/        <- helper code reused across projects
└── templates/     <- README template for new projects
```

## Project layout

Each project follows the same shape (see `templates/PROJECT_README_TEMPLATE.md`):

```
project-name/
├── README.md
├── requirements.txt
├── data/            <- raw/ and processed/ (large files are git-ignored)
├── notebooks/       <- 01-eda.ipynb, 02-model.ipynb, ...
├── src/             <- reusable code
└── reports/figures/ <- charts used in the README
```

## How to run a project

```bash
cd 01-supervised/project-name
pip install -r requirements.txt
jupyter lab
```

## Conventions

- Compare every model to a simple baseline and report the baseline in the README.
- Split time-ordered data by time, not randomly.
- Never commit API keys or passwords. Use a `.env` file (git-ignored).
- Do not commit large datasets. Link to the source instead.
- Number notebooks in the order they should be run.
