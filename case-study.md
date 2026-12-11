# Veltrix project case study

## Business problem

The brief covered residential buyers, tenants, investors and corporate clients across England, Scotland and Wales. The team had nearly four years of activity across about 19 million source records. Veltrix needed a way to identify meaningful differences in customer needs and behaviour, prioritise follow-up, and give sales, lettings and development teams a shared view of demand. The brief also asked the analytical team to explore seasonality and the March 2025 rush ahead of the stamp duty change.

## My contribution

| Area | Work I contributed |
|---|---|
| Data assembly | Helped convert source files for loading, set up PostgreSQL, created the schema and loaded the tables. Contributed to the initial data dictionary. |
| Quality and cleaning | Wrote and reran checks for keys, nulls, ranges, dates and orphan references. Worked on budget corrections and customer duplicate mapping, including checks for leads, sessions and campaign responses tied to merged IDs. |
| Customer features | Contributed SQL views for customer-level browsing activity and median viewed prices and rents used in budget imputation. |
| Segmentation | Helped compare candidate solutions and review differences in business outcomes. Built comparison and behaviour visuals in Power BI. |
| Reporting | Built the Executive Overview, Segment Deep Dive, Sales Pipeline and Agents, and Payments and Lettings pages. |

Team A's project plan records shared ownership across data analysts and data scientists. The screenshots are evidence of the four report pages. The project tracker recorded publishing and CRM activation as pending at the time it was updated.

## From insight to business action

| Finding in the report | Proposed action | What to measure |
|---|---|---|
| Portfolio-landlord-led customers had strong conversion and roughly £0.89bn in collected receipts. | Pilot a specialist investor queue for eligible enquiries. | First response time and conversion among comparable leads. |
| Browsing-heavy customers viewed properties frequently and made relatively few enquiries. | Test consent-based nurture and hand off to an agent when customers enquire or request a viewing. | Qualified enquiries, agent time per qualified lead and opt-outs. |
| The £200k to under £350k asking-price band attracted the most customer viewers in the shown demand view. | Use the pattern to investigate stock and development options alongside listing availability and transactions. | Enquiries and completions relative to available stock. |

## Rollout and measurement

The brief proposed writing segment and priority fields to the CRM, routing by customer need, and testing tailored outreach against standard treatment for six weeks. Randomise eligible, consented customers within a segment and compare qualified conversion, response time and agent workload. Once live, monitor assignment coverage and segment-size drift monthly. The brief proposed a review when relative segment-size change exceeds 20% and a full retrain every six months.

The 15% agent-time shift and influence on a London new-build launch were outcomes described in the brief. The portfolio evidence supports the analytical findings and proposed actions. It contains no measured rollout outcome or launch decision record.
