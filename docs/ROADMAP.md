
# SleepSense — Team Roadmap & Workflow

> **Note:** SleepSense is an educational AI/ML project, not a medical diagnostic tool.

## Project Goal
Build an interactive Streamlit dashboard that analyzes sleep patterns, visualizes relationships (sleep duration, stress, physical activity), and provides an ML-based sleep quality estimate.


## 8-Phase Plan (Learn → Build → PR → Merge)
1. **Phase 1 — Python Basics:** CSV loader, bounds check & data dictionary (`src/io_utils.py`, `dataset/data_dictionary.md`)
2. **Phase 2 — NumPy & Pandas:** Clean dataset, handle missing values/duplicates (`src/preprocess.py`, `dataset/processed/sleep_clean.csv`)
3. **Phase 3 — Statistics & EDA:** Mean, median, std, correlations & insights (`notebooks/03_eda_statistics.ipynb`)
4. **Phase 4 — Visualization:** 4+ reusable Matplotlib/Seaborn charts (`src/visualize.py`)
5. **Phase 5 — Machine Learning:** Leakage-safe Decision Tree & Random Forest pipeline (`src/train.py`)
6. **Phase 6 — Model Evaluation:** Task-matched metrics (Accuracy/F1/CM or MAE/R²) & final model lock (`src/evaluate.py`, `docs/evaluation_report.md`)
7. **Phase 7 — Streamlit App & DB:** Input form, charts, SQLite logging & ML inference (`app/streamlit_app.py`, `database/db_utils.py`)
8. **Phase 8 — Testing & Docs:** End-to-end `pytest`, `requirements.txt`, final `README.md` & report

## GitHub Workflow Rule
1. Never push directly to `main`.
2. Always sync first: `git switch main && git pull origin main`
3. Create a branch for your Issue: `git switch -c phase1-python-csv-loader`
4. Commit, push, and open a Pull Request linking the Issue (`Closes #1`).
5. Wait for review & merge before starting the next dependent phase.
