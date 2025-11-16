# Investment Advisor Data & Modeling Pipeline

This repository contains the scaffolding for downloading, enriching, and modeling equity and macro data inspired by 10+ legendary investing strategies. It covers:

1. **Data acquisition (2015-01-01 → 2025-09-30)** from the Financial Modeling Prep (FMP) API for the full S&P 500 universe and selected macro indicators (rates, FX, commodities).
2. **Data augmentation** steps that derive technical and fundamental trend features aligned with each investor's focus areas.
3. **Dataset assembly** into flat per-ticker CSVs plus consolidated parquet files with train/val/test splits (70/15/15) and 6‑month price targets.
4. **Exploratory analysis scripts** to sanity check coverage, feature completeness, and class/price distributions.
5. **A multi-head transformer** where each attention head receives only the features associated with a single investor strategy (masking enforced at runtime).
6. **Deployment utilities** to stage datasets to GCS, build a Vertex AI ready container, and launch training jobs.

> ⚠️ The pipeline assumes you have an FMP API key (`FMP_API_KEY`) and GCP credentials available locally. Network calls are encapsulated in Python modules so they can be mocked during testing.

See `scripts/` for orchestration entry points and `src/` for reusable modules. The latest S&P500 constituent list is cached in `data/sp500_constituents.csv`; refresh it anytime via `python scripts/update_sp500_index.py` (the Jupyter notebook runs this automatically before the pipeline). When re-running downloads you can:

- Skip equities entirely with `--skip-equities` (or set `SKIP_EQUITIES=1` for the notebook).
- Limit equity downloads to `price` and/or `fundamentals` using `--equity-components price` (or `fundamentals`, or both), while still honoring the `--start/--end` price window.
- Skip macro refreshes with `--skip-macro` (or `SKIP_MACRO=1`).

Augmentation now produces quarterly snapshots (e.g., `eps_Q1 ... eps_Q4`, `free_cash_flow_Q1 ...`) so each daily row carries the most recent four quarters of key metrics alongside the continuous fundamentals and technicals.

## Vertex AI Deployment (cloud/)

The `cloud/` directory mirrors a proven setup for packaging and submitting training jobs:

- `cloud/Dockerfile` – CUDA-enabled image that installs `requirements.txt` and runs `src.train` through `cloud.gcp_entry`.
- `cloud/cloudbuild.yaml` – builds/pushes the container via Cloud Build (with optional cache image).
- `cloud/submit_vertex_job.sh` – end-to-end helper that (optionally) uploads a dataset, builds the container, and submits a Vertex AI CustomJob backed by your arguments/environment.

### Typical workflow

1. Ensure `gcloud` is authenticated and your project has an Artifact Registry repo (defaults to `strategy-transformer` in `us-central1`).  
2. Populate a `.env` (auto-loaded) or export the following variables before running the script:
   - `PROJECT_ID`, `REGION`, `BUCKET` (without `gs://`) and optionally `SERVICE_ACCOUNT`.
   - `LOCAL_DATASET_PATH` / `DATASET_GCS_PATH` if you want to upload a different dataset (defaults to `data/datasets/sp500_dataset.parquet` ⇒ `gs://$BUCKET/datasets/sp500_dataset.parquet`).
   - `TRAIN_ARGS` (space-delimited string) for anything you’d normally pass to `python -m src.train` (e.g. `TRAIN_ARGS="--dataset gs://... --epochs 15 --batch-size 256"`).
   - `JOB_ENV_VARS` as a comma-separated `NAME=value` list for runtime env vars (e.g. `JOB_ENV_VARS="FMP_API_KEY=xxx,GCS_OUTPUT_PATH=gs://bucket/out"`).
   - `MACHINE_TYPE`, `ACCELERATOR_TYPE`, `ACCELERATOR_COUNT`, `IMAGE_REPO`, etc., if you need overrides.
3. Run `cloud/submit_vertex_job.sh`. The script uploads the dataset (unless `UPLOAD_DATASET=0`), builds the container via Cloud Build, and submits the job using the generated YAML spec. It works across projects/buckets/repos without manual edits—just override the env vars.

For lightweight experiments outside Vertex AI you can still use the Python helper at `scripts/submit_vertex_job.py`, but the `cloud/` workflow is the authoritative, battle-tested path and is now aligned with this project’s training entrypoint.
# stock-analyst
