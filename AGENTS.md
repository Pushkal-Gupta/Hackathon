# AGENTS.md

## Project

A record of hackathon projects, one folder per event. Each folder is submitted work: treat its logic and outputs as fixed results, not code to improve freely. Currently one project: `MotorQ_DS/`, vehicle telematics analysis (ignition and charging event extraction from telemetry and trigger data) for the MotorQ Data Science Internship Hackathon 2025.

## Setup

No requirements file. `MotorQ_DS` notebook metadata records Python 3.11.

```bash
git lfs pull
pip install pandas numpy matplotlib seaborn scipy scikit-learn tensorflow jupyter
```

## Commands

No tests, linter or build. The only check is re-running `MotorQ_DS/MOTORQ_DS_PUSHKAL.ipynb` top to bottom with a fresh kernel. Note: `MotorQ_DS/README.markdown` says `python vehicle_telematics_analysis.py`, but that script does not exist; the notebook is the implementation.

## Layout

- `README.md`: repository overview.
- `MotorQ_DS/MOTORQ_DS_PUSHKAL.ipynb`: the full analysis (cleaning, event extraction, battery association, smoothing).
- `MotorQ_DS/README.markdown`: schemas, data issues, design choices for the MotorQ project.
- `MotorQ_DS/*.csv`: committed outputs (`IgnitionEvents.csv`, `ChargingStatusEvents.csv`, `charging_sessions_smoothed.csv`, `ChargingEvents.csv`).
- `MotorQ_DS/*.png`: boxplots produced during analysis.
- `MotorQ_DS/problem_statement_ce.pdf`: the organizer's problem statement.
- `MotorQ_DS/Datasets/`: provided inputs; the `.zip` (Git LFS) also contains `telemetry_data.csv` (~210 MB), which is not committed unzipped.

## Conventions

- Python with pandas/numpy; timestamps normalized to UTC; source priority SYN > TRG > TLM for ignition events (see the project README).
- Notebooks are committed with outputs.
- Data-loading cells currently use absolute paths on the owner's machine (`/Users/...`). Output CSVs are written to the working directory.

## Rules / don't

- Do not change event-extraction logic, thresholds (e.g. the 300 s session gap, ±300 s battery match window) or committed output CSVs unless the task says so.
- Do not hand-edit output CSVs or PNGs; regenerate them from the notebook.
- Do not modify `problem_statement_ce.pdf` or anything in `Datasets/`.
- Do not commit unzipped raw data or new large files outside Git LFS.
- Do not commit a path change that only points at your local data copy.
- Keep changes inside one project folder.

## Before you finish

Re-run the notebook you changed top to bottom with a fresh kernel. If the change should not affect results, diff the regenerated CSVs against the committed ones and confirm they match. Make sure only intended files are modified (`git status`).
