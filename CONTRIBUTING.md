# Contributing to Hackathon Projects

This repository is a record of projects built during hackathons, one folder per event. Each folder is the work as submitted under time constraints, so the bar for changing it is different from a normal codebase. Currently there is one project, `MotorQ_DS/` (vehicle telematics analysis for the MotorQ Data Science Internship Hackathon 2025).

## What contributions are welcome

- Reproducibility fixes: making a notebook run on a fresh clone, for example replacing hard-coded absolute data paths with paths relative to the project folder.
- Bug reports and fixes where the code does not do what its README says.
- README corrections: wrong file names, missing run steps, broken links.

Open an issue first for:

- Anything that changes the submitted results: the output CSVs, the event-extraction logic, thresholds, or the figures.
- Changes to the problem statements or provided datasets.
- New project folders. This repository documents the owner's own hackathon work, so new projects are not generally accepted from outside.

## Setup

There is no requirements file. For `MotorQ_DS/`, the notebook imports pandas, numpy, matplotlib, seaborn, scipy, scikit-learn and TensorFlow, and was last run on Python 3.11:

```bash
git clone https://github.com/Pushkal-Gupta/Hackathon.git
cd Hackathon
git lfs pull     # the dataset zip in MotorQ_DS/Datasets/ is stored with Git LFS
pip install pandas numpy matplotlib seaborn scipy scikit-learn tensorflow jupyter
```

The full telemetry file (`telemetry_data.csv`, about 210 MB) is only inside `MotorQ_DS/Datasets/Motorq Data Science Assignment - 2025.zip`. Unzip it locally. The other input files are also in `MotorQ_DS/Datasets/`.

## Checking a change

There are no automated tests. To check a change, re-run the notebook (`MotorQ_DS/MOTORQ_DS_PUSHKAL.ipynb`) top to bottom with a fresh kernel. At the moment the data-loading cells point to absolute paths on the owner's machine; until that is fixed, point them at your unzipped copy and do not commit that edit unless it is the fix itself.

The notebook writes its output CSVs (`IgnitionEvents.csv`, `ChargingStatusEvents.csv`, `charging_sessions_smoothed.csv` and others) into the working directory. If your change is not meant to change results, confirm these match the committed versions.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the pull request small and limited to one project folder.
3. In the description, say what changed, how you checked it, and whether any output file changed. Link the issue if there is one.

Repository rules:

- Do not commit raw data. The large inputs stay in the LFS-tracked zip; do not add the unzipped `telemetry_data.csv`.
- Keep notebooks committed with their outputs, re-run so they match the code.
- Regenerate output CSVs and plots by running the notebook, never by editing them by hand.
- The provided datasets and problem statement belong to the event organizer. Do not modify them.

## Reporting bugs

Open an issue with the project folder, your OS and Python version, the versions of the libraries involved, the cell or command you ran, and the full traceback or the output you did not expect.

## License

By contributing, you agree that your contributions will be licensed under the same license as
this project (see [LICENSE](LICENSE)).
