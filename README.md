# End-to-End Data Science / Machine Learning Project

A Python project scaffold for building a machine learning solution from data exploration through deployment. The dataset, prediction target, and deployment platform have not been selected yet; those choices will shape the later pipeline.

## Project stages

1. Define the problem, target, success metric, and constraints.
2. Acquire the data and document its source and permissions.
3. Explore and validate the data; record data quality findings.
4. Build a reproducible preprocessing and training pipeline.
5. Evaluate against a simple baseline and select a model.
6. Package the model behind an interface and add operational checks.
7. Deploy, monitor, and document how to reproduce the release.

We will work through these stages in order. This first setup only creates the project foundation.

## Repository layout

```text
.
├── configs/              # Reproducible project and model settings
├── data/
│   ├── raw/               # Original data; contents stay out of Git
│   ├── interim/           # Intermediate transformed data
│   └── processed/         # Model-ready data
├── models/                # Generated model artifacts; contents stay out of Git
├── notebooks/             # Exploration and experiments
├── reports/figures/       # Generated plots; contents stay out of Git
├── src/ml_project/        # Reusable application and ML code
└── tests/                 # Automated checks, added with the pipeline
```

## Local setup (Windows PowerShell)

Requires Python 3.10 or newer.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
Copy-Item .env.example .env
python -m ml_project
```

On macOS or Linux, activate the environment with `source .venv/bin/activate` instead.

## Git and GitHub

Git is initialized locally. After creating an empty repository on GitHub, connect it and publish the first commit:

```powershell
git add .
git commit -m "Set up project scaffold"
git remote add origin https://github.com/<your-account>/<repository>.git
git push -u origin master
```

Replace the URL with the actual repository URL. Do not add datasets, credentials, or generated model files to Git.
