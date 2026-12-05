# FUNDAI-Final-Real-Estate-Price-Predictor-9

**Course:** Fundamentals of Artificial Intelligence (FUNDAI), Section 09282-FUNDAI
**Group:** 9
**Assigned Topic:** #9, Real Estate Price Predictor with "Why" Explainer

## Team
| Member | Role | Main files |
|---|---|---|
| John Benedict Z. Bengcolita | Data, cleaning, preprocessing, and finalizing | `01_data_cleaning.ipynb`,  ` Master_Notebook.ipynb`, `data/` |
| Dave Weckl O. Geonzon | Models, tuning, evaluation | `02_models.ipynb`, `models/`, `results/` |
| Jan Andrie Waper | Bias audit, explainer, Gradio app | `03_audit_explainer_app.ipynb`, `screenshots/` |

## Overview
A tabular regression system that predicts a house's sale price from its features and explains each prediction by showing which features raised or lowered the price. It uses Linear, Ridge and Lasso regression on the Ames Housing dataset and is deployed as an interactive Gradio demo with reliability warnings.

**Live demo:** [paste the final gradio.live link here] (the link only works while the Colab session is running; see `screenshots/` for backups)

## Results
| Metric | Target | Result (test set, final Ridge model) |
|---|---|---|
| R² | at least 0.85 | 0.958 |
| RMSLE | at most 0.16 | 0.087 |
| MAE | at most $20,000 | $11,575 |
| Fairness check | within 5 points of the overall error | no neighborhood with 15 or more test sales flagged |

On ten repeated random splits, Ridge averaged an R² of 0.939 and an MAE of about $12,800 and still met every target, so the single-split result above is on the optimistic side. The neighborhood audit measures accuracy only, not whether the underlying prices are fair. Full results are in the technical documentation.

## Dataset
- **Source:** Ames Housing Dataset, compiled by Dean De Cock (2011) from the Ames City Assessor's records; accessed through a Kaggle upload by kozue.
- **Size:** 2,930 home sales (2006 to 2010), 82 columns (79 property features, two ID columns, and the target `SalePrice`).
- **Note:** `NA` and `None` in several columns mean the feature is absent (for example, no alley, pool or fireplace), so they are kept as categories instead of treated as missing data.
- **License:** the Kaggle page lists the license as "Unknown." The data is used only for coursework.
- **Privacy:** public assessor records; no names or personal identifiers.

## Ethics and bias
Home prices carry the history of redlining and neighborhood segregation, and features such as Neighborhood can act as proxies for race or income. We audit prediction error by neighborhood, test the model with and without Neighborhood, and present results as estimates, not appraisals. Neighborhoods with very few sales are flagged, not judged. Full analysis is in the technical documentation.

## Method
1. Clean the data: keep `NA`/`None` as categories, drop Order and PID, remove houses over 4,000 sq ft, split 80/20, then fill Lot Frontage with the training-set neighborhood median
2. Preprocess: log-transform `SalePrice`, one-hot encode categories, scale numbers
3. Train Linear Regression (baseline), Ridge and Lasso with 5-fold cross-validation
4. Evaluate: R², RMSLE, MAE, RMSE, plus a tuning log and repeated random splits
5. Bias audit: error by neighborhood, with vs. without Neighborhood
6. Explainer: contribution = coefficient x (input value - training average), shown as a percentage effect on price
7. Gradio app: example houses, sliders, estimated price with a range, reliability check, and a list and chart of what raised or lowered the price

## Repository structure
```
FUNDAI-Final-Real-Estate-Price-Predictor-9/
├── README.md
├── Master_Notebook.ipynb         # Everything in one Colab notebook (Restart and run all)
├── 01_data_cleaning.ipynb        # Member 1: data, cleaning, preprocessing
├── 02_models.ipynb               # Member 2: models, tuning, evaluation
├── 03_audit_explainer_app.ipynb  # Member 3: bias audit, explainer, Gradio app
├── data/
│   ├── AmesHousing.csv
│   └── processed/prepared.joblib
├── models/models.joblib
├── results/                      # metrics.csv, tuning_log.csv
├── screenshots/                  # Gradio demo screenshots
└── docs/                         # M1 proposal and technical documentation
```

## How to run
1. In Google Colab, choose **File > Open notebook > GitHub**, paste this repo's URL, and open `Master_Notebook.ipynb`. (Or download it and use **File > Upload notebook**.)
2. If the data does not load automatically, upload `data/AmesHousing.csv` to the Colab file panel.
3. Choose **Runtime > Restart and run all**.
4. The last cell launches the Gradio demo and prints a public `gradio.live` link.

The three numbered notebooks are the same pipeline split by member. They run in order (01, 02, 03), and each saves the file the next one loads (`data/processed/prepared.joblib`, then `models/models.joblib`).

## Progress
- [x] M1: Proposal and architecture (Nov 28)
- [x] M2: Working prototype (Dec 5): notebooks, trained models and demo are in the repo
- [ ] M2: Draft documentation PDF (in progress)
- [ ] M3: Final artifacts (Dec 7, 8:00 AM)
- [ ] M4: Individual defense (Dec 10 to 15)

## AI-use disclosure

We used Claude (Anthropic) as an AI assistant during this project. It was used to:

- explain the project requirements and milestones and help us plan the timeline;
- suggest the Ames Housing dataset and the modeling approach (Linear, Ridge and Lasso regression with a feature-contribution explainer);
- draft text for the proposal and the technical documentation, which we reviewed and edited;
- write the starter code for the notebooks (data cleaning, models, bias audit, explainer, repeated splits) and the Gradio app, which we ran on our data, checked and revised;
- check our dataset file and results (row and column counts, how "NA" and "None" values are coded, outlier houses, and issues in our outputs).

We did the following ourselves: choosing the final dataset version, downloading it, confirming its license on the Kaggle page, running and checking the notebooks, building the architecture diagram in Word, taking the screenshots, formatting the documents, checking the references, and deciding which cleaning steps and target metrics to adopt. [Confirm this list is true for your group and add who ran the notebooks.]

## References
De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing data as an end of semester regression project. *Journal of Statistics Education, 19*(3). http://jse.amstat.org/v19n3/decock.pdf

kozue. (n.d.). *Ames Housing Dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/shashanknecrothapa/ames-housing-dataset
