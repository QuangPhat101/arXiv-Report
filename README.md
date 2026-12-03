# arXiv Data Science Project: Report

Jupyter Book documentation for the Introduction to Data Science group project at VNUHCM University of Science (HCMUS), covering Milestone 1 (Data Crawling) and Milestone 2 (Parsing and Standardization).

## Local build and preview

```bash
pip install "jupyter-book>=2" ipykernel pandas numpy matplotlib psutil
jupyter-book build --html --execute
```

Static HTML output is written to `_build/html`. To preview locally on `http://localhost:3000`:

```bash
jupyter-book start
```

## Deployment

GitHub Actions (`.github/workflows/deploy.yml`) re-executes the notebooks from the checked-in artifacts in `milestone1/data/` and `milestone2/data/` and deploys `_build/html` to GitHub Pages on every push to `main`.
