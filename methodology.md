# Veltrix methodology

## 1. Data preparation

I used PostgreSQL to load and profile customer, lead, agent, web session, property activity, transaction and payment data. Quality checks covered unique keys, missing values, orphan references, date order and numeric ranges. Cleaning included standardising lead-source and country labels, reviewing purchase-budget unit errors, and using a surviving customer ID to reconcile duplicate-linked records. The modelling export was checked for 101,598 unique, nonblank customer IDs.

Customer-level features summarised budget, browsing and pipeline activity. Property viewing data supplied demand measures by property region, type, purchase-price band and rent band. Property region describes the property viewed. A customer may appear in several demand categories.

## 2. Customer segmentation

The Power BI candidate set used k-prototypes because the inputs mix numeric features and categorical attributes.

| Input type | Features |
|---|---|
| Numeric | Estimated budget, total sessions, total enquiries and recorded visits |
| Categorical | Buyer position, finance type, primary intent, customer type and overseas flag |

For budgets, the model used a positive stated value where available, then the median asking price or rent viewed, then the median for the relevant intent. Purchase and rental budgets were log-transformed and scaled separately. Activity counts were capped at the 99th percentile, log-transformed, standardised and downweighted. Customer identifiers, conversion and payment outcomes were excluded from fitting. Historic activity was used for exploratory profiling and its timing relative to conversion was unverified.

The dashboard compares six-, seven- and eight-segment candidates. Each candidate was fitted on the same random sample of 5,000 customers at gamma 1 across three random seeds. The lowest-cost initialisation for each candidate was used to assign all 101,598 customers. I reviewed sampled silhouette, agreement across seeds and business interpretability.

| Dashboard candidate | Sampled silhouette | Mean agreement across seeds (ARI) |
|---|---:|---:|
| Six segments | 0.261 | 0.676 |
| Seven segments | 0.265 | 0.440 |
| Eight segments | 0.253 | 0.661 |

The seven-segment candidate scored slightly higher on silhouette. The eight-segment candidate had higher agreement across seeds than the seven-segment candidate and provided more useful business profiles for the report walkthrough. Segment labels are provisional descriptions. Buyer position was an input, so labels such as first-time-buyer-led partly reflect information already present in the dataset.

## 3. Power BI reporting

I used Power Query to prepare report tables and DAX to calculate customer counts, conversion, receipts and performance indices. A customer-to-segment bridge supports candidate and segment filtering. Segment names and IDs are interpreted within a candidate, as assignment can change across candidates. The Overview screenshot includes several candidate solutions. Segment bars in that view can overlap and should be read with a single candidate selected in the report.

| Metric | How to interpret it |
|---|---|
| Segment size | Distinct customers under the current report filters. The 102K card rounds 101,598. |
| Customer conversion | Customer-level conversion among records with a known outcome. The Deep Dive shows 24.63% overall and 59.83% outcome coverage. Coverage varies by segment. |
| Lead conversion | Lead-level conversion shown on the Pipeline page as 17.39%. The reporting unit is a lead. |
| Recorded transactions | 16,665 recorded transactions shown in the report total. |
| Collected receipts | Approximately £3.65bn in recorded collections. The report uses “Revenue” on some visuals. The breakdown includes completion balances, deposits and rent. |
| Behaviour index | A value of 100 is the overall reference. An index of 282 indicates 2.82 times the reference for that activity. |
| Late payment | The 7.45% KPI and the share of records labelled “Paid late” in the status chart are displayed separately. Use the underlying measure definition before comparing these percentages. |

## 4. Interpretation limits

This case study supports exploratory segmentation and operational reporting. Outcome coverage affects conversion comparisons, and agreement across random starts measures sensitivity to initialisation. Segment priority is a business review aid. Proposed follow-up actions require testing before their impact can be assessed.
