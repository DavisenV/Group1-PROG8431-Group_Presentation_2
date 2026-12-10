# PROG8431 – Group Presentation 2: Classification

**Predicting machine failure with logistic regression and Naive Bayes**

Group 1, PROG8431 – Data Analysis, Mathematics, Modeling and Algorithms (Conestoga College)

| Name | Student ID |
|---|---|
| Davisen Veerasamy | 8899632 |
| Carlos Gutierrez | 9118309 |
| Nnamdi Ikengah | 9085175 |

## Project

Using the same study file we built for linear regression in Workshop C, we ask a predictive-maintenance question: **can we tell, from the readings, whether a milling-machine run will fail?**

- **Data:** the AI4I 2020 Predictive Maintenance dataset (10,000 runs), joined with product-type specifications, Environment Canada weather, and IESO electricity price and demand.
- **Dependent variable:** `machine_failure` (binary, 3.39% of runs fail).
- **Predictors:** 18 variables. Failure flags and rule margins are left out to avoid data leakage.
- **Split:** 60% training / 40% test, chosen so the test set holds enough of the rare failure class.
- **Models:** logistic regression and Gaussian Naive Bayes.
- **Comparison:** confusion matrices for train and test, accuracy, balanced accuracy and sensitivity, plus precision and AUC.

### Main result (test set, 0.5 cut-off)

| | Accuracy | Balanced Accuracy | Sensitivity | Precision | AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.971 | 0.639 | 0.285 | 0.597 | 0.923 |
| Naive Bayes | 0.952 | 0.726 | 0.485 | 0.335 | 0.908 |

Accuracy is misleading because failures are rare ("always No Failure" scores 96.8%). Naive Bayes catches almost twice as many failures (63 vs 37 of 130), so we chose it as the best classifier. The notebook also discusses when logistic regression is preferable, including with a lower cut-off.

## Repository contents

| Path | Description |
|---|---|
| `Group_Presentation_2.ipynb` | The notebook we submit and present |
| `data/study_file.csv` | The study file the notebook reads (from Workshop C) |
| `data/predictive_maintenance.csv` | Original AI4I 2020 data |
| `data/product_type_specs.csv` | Product-type specifications |
| `data/external/` | Weather, electricity price (HOEP) and Ontario demand data |
| `docs/` | Assignment instructions |
| `pyproject.toml`, `uv.lock`, `requirements.txt` | Python dependencies |

## How to run

Requires Python 3.14 or newer.

```bash
git clone https://github.com/DavisenV/Group1-PROG8431-Group_Presentation_2.git
cd Group1-PROG8431-Group_Presentation_2

python -m venv .venv

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

python -m pip install -r requirements.txt
```

Open `Group_Presentation_2.ipynb`, select the `.venv` kernel, and run the cells in order from the top. Run it from the repository root so the relative `data/` paths work.

If you use [uv](https://docs.astral.sh/uv/), `uv sync` does the same setup from `pyproject.toml` and `uv.lock`.
