# Decision Note: Review Queue at the 8% Limit

## Decision

Rank November to December subscribers by the Random Forest churn score and send the top 8% to the retention team for **human review**. The queue is a prioritised reading list. It does not trigger offers.

## Queue size

| Item | Count |
|---|---|
| Eligible customers scored (denominator) | 106,974 |
| Capacity limit | 8% |
| **Customers in the queue** | **8,557** (8.00%) |
| Lowest churn score admitted | 0.7075 |
| Queue members with a known outcome | 8,408 |
| Queue members with an unknown outcome | 149 |
| Actual churners in the queue | 4,262 |
| Known churners in the test months | 18,002 |

The queue file is `results/final_customer_review_queue.csv`. Scores for all 106,974 customers are in `results/final_test_predictions.csv`.

The denominator is every unique subscriber scored in the test months, including 1,830 whose churn label is unknown. Those customers can be ranked, because scoring needs no label, but they are left out of precision, recall and the error counts.

## Simulated costs

Classroom assumptions from the brief: a missed churn event costs 100 units, an unnecessary contact adds 5 units, and every contact costs 1 unit.

| Cost component | No-contact baseline | Review queue |
|---|---|---|
| Missed churn events | 18,002 | 13,740 |
| Unnecessary contacts | 0 | 4,146 |
| Number of contacts | 0 | 8,557 |
| Missed churn cost (×100) | 1,800,200 | 1,374,000 |
| Unnecessary contact cost (×5) | 0 | 20,730 |
| Contact cost (×1) | 0 | 8,557 |
| **Total simulated cost** | **1,800,200** | **1,403,287** |

Difference: 396,913 units in favour of the queue scenario. Source: `results/business_cost_comparison.csv`.

## Why this is not evidence of intervention impact

1. **The calculation assumes its own answer.** A churner who lands in the queue is counted as "not missed". That treats being identified as being retained. In the data, all 4,262 of those customers still churned.
2. **No treatment was applied or recorded.** The dataset has no offer, no contact log and no control group, so there is nothing to compare contacted customers against.
3. **The costs are invented for the exercise.** 100, 5 and 1 are classroom units, not NovaLink's actual costs. Different values would give a different total.
4. **Ranking well is not the same as changing behaviour.** The model predicts who is likely to leave. Whether those customers can be persuaded to stay is a separate question, and the most likely leavers may be the hardest to keep.

The 396,913 figure is therefore the result of an accounting scenario. It shows how the costs would add up if every identified churner were retained, which is an upper bound and not an estimate.

## What would give real evidence

Randomly split the queue into a contacted group and a held-out group, record who churns in each, and compare. The difference in churn between the two groups is the intervention effect, and it gives a measured value to put in place of the 100-unit assumption.
