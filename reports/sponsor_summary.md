# Sponsor Summary: Telecom Customer Plan Fit and Retention (UC05)

**Prepared for:** NovaLink Mobile retention sponsors
**Data:** 600,000 simulated subscriber snapshots, January to December 2025
**Status:** Review aid only. It does not send offers and does not show that an offer prevents churn.

## 1. Business question

Which subscribers should the retention team look at first, given that the team can review at most 8% of eligible customers, and how far can the ranking be trusted on later months?

A second question supports plan-fit conversations: how much data is each subscriber likely to use next month?

## 2. Verified metrics

| Metric | Value | Denominator |
|---|---|---|
| Raw records received | 600,000 | all records in the JSONL file |
| Exact duplicate deliveries removed | 7,200 | raw records |
| Unique subscribers after de-duplication | 592,800 | one row per subscriber |
| Subscribers with a known churn outcome | 582,576 | 10,224 "unknown" labels excluded |
| Churned in the next 30 days | 98,561 | known outcomes |
| **Overall churn rate** | **16.92%** (95% CI 16.82% to 17.01%) | known outcomes |
| Average monthly fee | ₹589.82 | 590,470 records with a fee |
| Average data usage | 27.08 GB | 584,802 records with usage |

What moves churn, and what does not:

- **Contract type matters most.** Month-to-month 20.61%, Prepaid 17.41%, Annual 13.06%, Two-year 12.09%.
- **Region matters a little.** East 18.10% is the highest and West 15.89% the lowest.
- **Plan type does not.** All four plans sit between 16.83% and 17.03%. Basic (16.83%, CI 16.65 to 17.01) against Premium (17.03%, CI 16.83 to 17.22) gives z = -1.449, p = 0.147, so there is no evidence of a real difference.
- **Service experience is associated with churn.** Churners averaged a 4.36% dropped-call rate against 3.00% for non-churners, and 7.84 outage minutes against 6.81. Satisfaction falls from 4.20 with no support contacts to 2.83 with four or more.
- **Churn is stable over the year**, between 16.64% and 17.19% in every month.

## 3. Queue-capacity result

The Random Forest model was chosen on the September to October validation months and then scored once on the held-out November to December months.

| Item | Result |
|---|---|
| Customers scored (November to December) | 106,974 |
| Review queue at the 8% limit | **8,557 customers (8.00% of 106,974)** |
| Queue members with a known outcome | 8,408 (149 have an unknown label) |
| Actual churners in the queue | 4,262 |
| Precision at 8% | 50.69% (4,262 of 8,408) |
| Recall at 8% | 23.68% (4,262 of 18,002 known churners) |

About half of the customers in the queue did churn, against a 17.12% churn rate in the test months as a whole, so the queue is roughly three times richer in churners than a random selection. It still reaches fewer than one in four of all churners: 13,740 known churners fall outside the queue.

Under the classroom cost assumptions the queue scenario totals 1,403,287 units against 1,800,200 for no contact. See `decision_note.md` for why this is a scenario figure and not a saving.

## 4. Model limitations

- **Moderate ranking power.** ROC-AUC is about 0.74 for every model tried (Logistic Regression, Random Forest, Keras MLP). The three are close enough that the choice between them is not decisive.
- **Many false alarms at the default threshold.** On the test months, at a 0.5 cut-off, the model flagged 22,510 customers who stayed and missed 7,028 who left. Errors are highest for month-to-month customers (34.92%) and lowest for two-year contracts (17.67%).
- **Some invalid values remain in the cleaned data.** Labels, types, duplicates and unknown outcomes were handled, but out-of-range values were not removed: for example 439 negative fees, 517 dropped-call rates above 100%, and 2,367 satisfaction scores outside 1 to 5. These are under 0.5% of records each, but they did enter the KPIs and the models.
- **Satisfaction is missing for 10.93% of subscribers** and was filled with the median.
- **One snapshot per subscriber.** The model sees no history, so it cannot react to a sudden change in behaviour.
- **Simulated data.** Results describe this fictional dataset and should not be read as NovaLink's real churn behaviour.
- **No intervention evidence.** Nothing here shows that contacting a customer changes whether they leave.

## 5. Next-month data usage

A Random Forest regressor predicts next-month usage with a mean absolute error of 4.30 GB (RMSE 8.06 GB, R² 0.952) on the test months, against 21.73 GB for a median baseline. Most of this accuracy comes from current-month usage, which strongly predicts next month's.

## 6. Customer segments

KMeans grouped the 379,105 training-period subscribers into four usage segments:

| Segment | Size | Profile |
|---|---|---|
| 0 | 94,539 (24.9%) | Mid-to-high usage, mostly Premium: about 36 GB, ₹825 per month |
| 1 | 117,540 (31.0%) | Low usage, Basic and Standard, shorter tenure (about 30 months) |
| 2 | 50,131 (13.2%) | Heavy data, almost all Unlimited: about 91 GB, ₹1,203 per month |
| 3 | 116,895 (30.8%) | Low usage, Basic and Standard, long tenure (about 91 months) |

The segments describe usage and spend. Churn rates are nearly the same in all four (16.7% to 17.0%), so they are useful for plan-fit conversations and not for finding churn risk.

## 7. Recommended next investigation

1. **Run a controlled retention test.** Randomly hold out part of the 8% queue from contact and compare churn. This is the only way to learn whether outreach works, and it replaces the classroom cost assumptions with measured ones.
2. **Look at month-to-month and prepaid customers first.** They churn most and are where the model is least accurate.
3. **Add range checks to the cleaning step** (negative values, rates above 100%, scores outside 1 to 5) and re-run to confirm the results hold.
4. **Tune the decision threshold on validation data** using the stated costs, instead of the default 0.5.
