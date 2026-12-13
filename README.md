# UC05: Telecom Customer Plan Fit and Retention

Analysis and decision-support prototype for NovaLink Mobile, a fictional mobile provider. The project takes a deliberately unclean JSONL snapshot of 600,000 subscriber records through intake, cleaning, SQL, EDA, statistics, classical machine learning, clustering and a Keras MLP, and ends with a ranked retention review queue limited to 8% of customers.

The output is a review aid. It does not send offers and does not show that outreach prevents churn.

## Headline results

| Item | Result |
|---|---|
| Raw records / exact duplicates removed | 600,000 / 7,200 |
| Unique subscribers | 592,800 |
| Overall churn rate (known outcomes) | 16.92% (95% CI 16.82% to 17.01%) |
| Selected churn model | Random Forest (validation ROC-AUC 0.7414) |
| Review queue on the test months | 8,557 of 106,974 customers (8.00%) |
| Precision / recall at 8% | 50.69% / 23.68% |
| Simulated cost, queue against no contact | 1,403,287 against 1,800,200 units |
| Next-month usage regression (test) | MAE 4.30 GB, R² 0.952 |

## Presentation

A 16-slide HTML presentation of the project is in [`presentation/index.html`](presentation/index.html). Download the file and open it in a browser. Move with the arrow keys or the on-screen buttons, and hover the cards and bars for detail.

| | |
|---|---|
| ![Slide 1: Title](docs/screenshots/slide-01.png) | ![Slide 2: The question](docs/screenshots/slide-02.png) |
| ![Slide 3: Data cleaning](docs/screenshots/slide-03.png) | ![Slide 4: Churn at a glance](docs/screenshots/slide-04.png) |
| ![Slide 5: What moves churn](docs/screenshots/slide-05.png) | ![Slide 6: Service experience](docs/screenshots/slide-06.png) |
| ![Slide 7: Validation design](docs/screenshots/slide-07.png) | ![Slide 8: Model comparison](docs/screenshots/slide-08.png) |
| ![Slide 9: The 8% queue](docs/screenshots/slide-09.png) | ![Slide 10: What the queue buys](docs/screenshots/slide-10.png) |
| ![Slide 11: Simulated cost](docs/screenshots/slide-11.png) | ![Slide 12: Error analysis](docs/screenshots/slide-12.png) |
| ![Slide 13: Usage prediction](docs/screenshots/slide-13.png) | ![Slide 14: Customer segments](docs/screenshots/slide-14.png) |
| ![Slide 15: Limitations](docs/screenshots/slide-15.png) | ![Slide 16: Next steps](docs/screenshots/slide-16.png) |

## Deliverables

| Required deliverable | Where it is |
|---|---|
| Reproducible notebook | [`notebook/UC05_Telecom.ipynb`](notebook/UC05_Telecom.ipynb) |
| Sponsor summary | [`reports/sponsor_summary.md`](reports/sponsor_summary.md) |
| Model evidence | [`reports/model_evidence.md`](reports/model_evidence.md) |
| Decision note | [`reports/decision_note.md`](reports/decision_note.md) |
| Presentation (extra) | [`presentation/index.html`](presentation/index.html) |

## Repository structure

```
├── notebook/
│   └── UC05_Telecom.ipynb        Full analysis, phases 1 to 20, with saved outputs
├── reports/
│   ├── sponsor_summary.md        Business question, metrics, queue result, limitations
│   ├── model_evidence.md         Split, model comparison, metrics, failure examples
│   └── decision_note.md          Queue size and simulated costs at the 8% limit
├── results/                      CSV outputs written by the notebook (see below)
│   ├── eda/
│   └── kpis/
├── figures/                      28 charts extracted from the notebook outputs
├── models/                       Small saved models and preprocessors
├── presentation/
│   └── index.html                16-slide HTML presentation
├── docs/screenshots/             Slide screenshots used in this README
├── requirements.txt
└── README.md
```

## Notebook phases

| Phase | Content |
|---|---|
| 1 to 2 | Business understanding, imports |
| 3 | JSONL intake and HTTP GET retrieval with `requests` |
| 4 to 5 | Data understanding, schema validation, duplicate check, row-count audit |
| 6 | Cleaning: label standardisation, type conversion, churn target mapping, missing values |
| 7 | SQL practice: SELECT, WHERE, GROUP BY, COUNT, AVG, SUM |
| 8 | EDA with ten charts |
| 9 | Business KPIs |
| 10 | Confidence intervals and a two-proportion z-test (Basic against Premium) |
| 11 to 12 | Time-based split and preprocessing pipeline |
| 13 | Logistic Regression and Random Forest churn models |
| 14 | KMeans customer segmentation (4 segments) |
| 15 | Keras MLP for churn |
| 16 | Model comparison at the 8% review capacity |
| 17 | Final test and customer review queue |
| 18 | Simulated business cost comparison |
| 19 | Error analysis: false positives and false negatives |
| 20 | Next-month data usage regression |

## Output files in `results/`

| File | Rows | Content |
|---|---|---|
| `row_count_audit.csv` | 2 | Row counts before and after duplicate removal |
| `kpis/kpi_summary.csv` | 7 | Customers, churn rate, fee and usage KPIs |
| `kpis/churn_by_plan.csv`, `contract_distribution.csv`, `region_distribution.csv` | 4 to 5 | KPI breakdowns |
| `eda/*.csv` | small | Churn by plan, region, contract and month; usage by plan; correlations |
| `statistical_results.csv` | 4 | Basic against Premium z-test |
| `classical_model_comparison.csv` | 2 | Logistic Regression and Random Forest on validation |
| `all_model_comparison.csv` | 3 | The same, plus the Keras MLP |
| `phase16_model_comparison.csv` | 2 | Validation metrics with precision and recall at 8% |
| `final_test_metrics.csv` | 9 | Queue size, precision and recall at 8% on the test months |
| `final_test_predictions.csv` | 106,974 | Churn score and risk rank for every test customer |
| `final_customer_review_queue.csv` | 8,557 | The top 8% review queue |
| `business_cost_comparison.csv` | 7 | Simulated costs, queue against no contact |
| `false_positives.csv` / `false_negatives.csv` | 22,510 / 7,028 | Misclassified test customers at threshold 0.5 |
| `errors_by_plan.csv`, `errors_by_region.csv`, `errors_by_contract.csv` | 4 to 5 | Error rates by group |
| `customer_segments.csv` | 379,105 | KMeans segment for each training-period customer |
| `segment_profiles.csv` | 4 | Mean feature values per segment |
| `usage_regression_validation_comparison.csv`, `usage_regression_test_comparison.csv` | 2 | Regression metrics |
| `next_month_usage_predictions.csv` | 104,936 | Actual and predicted next-month usage on the test months |

## How to run

1. Install Python 3.11 and the dependencies:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # Windows
   pip install -r requirements.txt
   ```

2. Place the raw dataset at `data/raw/UC05_Telecom_Plan_Fit_Unclean_600k.jsonl`. It is about 293 MB and is not included in this repository.

3. Create these empty folders next to `notebook/` if they are missing: `data/processed`, `outputs/tables`, `results`.

4. Phase 7 needs a local MySQL server with an empty database named `telecom_db`. The notebook connects as `root` on `127.0.0.1:3306` and asks for the password at run time.

5. Open `notebook/UC05_Telecom.ipynb` and run all cells in order. The notebook starts a temporary local HTTP server on port 8000 for the HTTP GET step and shuts it down afterwards.

The notebook writes its outputs to `../results`, `../outputs/tables` and `../data/processed`, relative to the `notebook/` folder. In this repository `row_count_audit.csv` has been placed in `results/` with the other outputs.

## Files not included

These are too large for GitHub or can be regenerated by running the notebook.

| File | Size | Reason |
|---|---|---|
| Raw JSONL dataset | 293 MB | Above GitHub's 100 MB file limit |
| `telecom_cleaned_phase6.csv` | 76 MB | Regenerated in Phase 6 |
| `train_data.csv`, `validation_data.csv`, `test_data.csv` | 49, 14 and 14 MB | Regenerated in Phase 11 |
| `random_forest_model.pkl` | 171 MB | Above the limit, regenerated in Phase 13 |
| `usage_regression_model.pkl` | 167 MB | Above the limit, regenerated in Phase 20 |

`models/` contains the small artefacts: the Keras MLP, the logistic regression model, the KMeans model and the three preprocessors.

## Known limitations

- **Out-of-range values are still in the cleaned data.** Cleaning covered labels, types, duplicates and unknown outcomes, but not range checks. Negative fees (439 records), negative usage (411), dropped-call rates above 100% (517) and satisfaction scores outside 1 to 5 (2,367) remain. Each affects under 0.5% of records.
- **The SQL section uses MySQL.** The brief lists SQLite. In the saved run the 50,000-row sample had been appended to the table six times, so the table held 300,000 rows. Counts and sums in the SQL outputs are six times too high. Percentages and averages are not affected.
- **`phase16_model_comparison.csv` has no MLP row.** The MLP's results at 8% are printed in the notebook and listed in `reports/model_evidence.md`.
- **The review queue includes 149 customers with an unknown churn label.** The 8% is taken from all 106,974 scored customers. Precision and recall use only the 8,408 queue members with a known outcome.
- **The MLP is not seeded**, so its metrics change slightly on each run.
- **The regression baseline is a median**, not a linear model.
- **The cost comparison is a classroom scenario.** It counts an identified churner as retained and is not evidence that outreach works. See the decision note.

## Data

The dataset is fictional, simulated and pseudonymous. It contains no real names, phone numbers or addresses.

## Tools

Python 3.11, Jupyter Notebook, Pandas, NumPy, Requests, Matplotlib, Seaborn, statsmodels, scikit-learn, TensorFlow/Keras, SQLAlchemy with MySQL.
