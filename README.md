# Blinkit Customer Churn Analysis

Exploratory analysis, K-Means customer segmentation and a Random Forest churn model on 16,093 Blinkit customer records. Built by team **HareNTortoise** (three members) for **Strategy Storm 2025**; the competition deck is [`SS2025.pdf`](SS2025.pdf).

**Notebooks** (rendered on nbviewer):

| Notebook | What it does |
| --- | --- |
| [`Dataset_Analysis.ipynb`](https://nbviewer.org/github/Praso28/BlinkIt-Churn_Analysis/blob/main/Dataset_Analysis.ipynb) | Data checks, churn rate by plan, agreement, age and tenure, behavioural box plots |
| [`RandomForest.ipynb`](https://nbviewer.org/github/Praso28/BlinkIt-Churn_Analysis/blob/main/RandomForest.ipynb) | Random Forest churn classifier, feature importance, partial dependence plots |
| [`CustomerSegmentation(K-Means).ipynb`](https://nbviewer.org/github/Praso28/BlinkIt-Churn_Analysis/blob/main/CustomerSegmentation%28K-Means%29.ipynb) | Four K-Means segments, high-risk segments, and a what-if simulation of lower billing delay and fewer support calls |

---

## Dataset

16,093 customers, no missing values. Columns:

| Column | Meaning |
| --- | --- |
| `UserID` | Customer identifier |
| `CustomerAge`, `Sex` | Demographics |
| `Tenure` | Length of association with Blinkit |
| `ServiceUsageRate` | How often the service is used |
| `SupportCalls` | Number of support calls |
| `BillingDelay` | Billing delay |
| `PlanType` | Basic, Standard or Premium (roughly a third each) |
| `AgreementDuration` | Monthly, Quarterly or Annual (roughly a third each) |
| `TotalExpenditure` | Total spend |
| `RecentActivity` | Recency of last activity |
| `Churn` | 1 if the customer churned, else 0 |

The CSV (`SS2025Dataset.csv`) was provided by the competition and is **not included** in this repository. To re-run the notebooks, place it next to them and update the `read_csv` path at the top of each notebook.

---

## Methods

1. **EDA** (pandas, Matplotlib, Seaborn): churn rate by plan type, agreement duration, age group and tenure cohort; box plots of usage, support calls, billing delay and spend for churned vs retained customers.
2. **Churn prediction**: `RandomForestClassifier` (100 trees) on label-encoded features, 80/20 train/test split, with feature importances and partial dependence plots.
3. **Segmentation**: K-Means with 4 clusters on standardised Tenure, ServiceUsageRate, SupportCalls, BillingDelay, TotalExpenditure and RecentActivity.
4. **What-if simulation**: for the high-risk clusters, cut support calls by 40 % and billing delay by 65 %, then re-score churn with the Random Forest.

---

## Findings

All numbers below are printed in the notebook outputs.

- **Overall churn is 47.35 %.**
- **Billing delay is the strongest churn signal.** Random Forest importances: BillingDelay 0.44, SupportCalls 0.16, Tenure 0.11, ServiceUsageRate 0.08. PlanType contributes almost nothing (0.004).
- **Plan type barely matters**: Basic 47.9 %, Standard 47.9 %, Premium 46.3 %.
- **Monthly agreements churn most**: Monthly 51.2 %, Annual 46.7 %, Quarterly 44.0 %.
- **Older customers churn more**: 53 to 54 % for ages 51 and up, against 44 to 45 % for younger groups.
- **Two of the four K-Means segments are high risk**, with churn of 74.5 % and 71.7 %, against 15.1 % and 20.4 % in the other two.
- **Simulation**: with fewer support calls and shorter billing delays in the high-risk segments, the model's predicted churn falls from 47.3 % to 11.2 %.

### Caveats

- The Random Forest scores near-perfectly on the held-out split (11 errors in 3,219 rows). That points to a very separable, likely synthetic, competition dataset, so the accuracy should not be read as real-world performance.
- The simulation re-scores the same customers with the trained model; it shows how strongly the model relies on billing delay and support calls, not a causal effect.
- In the segmentation notebook the model is trained with `UserID` and the cluster label as features.

---

## Recommendations

1. **Fix billing first**: shorten billing delays, the largest driver in the model.
2. **Proactive support** for customers with many support calls or billing issues.
3. **Move monthly customers to longer agreements** with incentives.
4. **Target the two high-risk segments** with personalised retention offers.

---

## Tech

Python, pandas, Matplotlib, Seaborn, scikit-learn, Jupyter / Google Colab.

## License

[MIT](LICENSE)
