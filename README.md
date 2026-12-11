# Veltrix Property Group | Customer Segmentation in Power BI

Veltrix is a UK estate agency and new-homes developer operating across 36 locations. In this case study, leads entered much the same workflow even when customers needed different kinds of support. Team A spent 15 working days bringing together CRM, website, sales, lettings and payments data to explore where segment-based follow-up could help.

## My role on Team A

I worked as a **Data Analyst in a cross-functional team of data analysts and data scientists**. I helped build the PostgreSQL customer view, checked data quality and contributed SQL features for modelling. I worked with the data scientists to compare clustering candidates, then used the segment evidence to build profiles and reporting for sales, lettings and marketing.

In **Week 3**, I completed the workflow from profiling to handover. I built index-versus-average charts, drafted segment names and persona cards, proposed priority tiers and produced the property demand report. I finalised the Power BI semantic model and DAX measures, completed all four report pages and published to Power BI Service. I prepared the CRM upload and consent-filtered campaign audiences, added data quality and segment-drift checks, and contributed to the final presentation and retrospective.

**Tools** · PostgreSQL, Python, Power Query, Power BI and DAX  
**Case study period** · January 2023 to September 2026  
**Reporting scope** · 101,598 customers in the segmentation dataset, 95,804 leads and 16,665 recorded transactions

[Case study and project scope](case-study.md) · [Methodology and KPI notes](methodology.md) · [Segment profiles](segment-profiles.md) · [Model experiments](model-experiments.md)
## What the report shows

- **Portfolio landlords combined strong conversion with high receipts.** In the eight-segment view, portfolio-landlord-led customers showed 34.63% customer conversion, 90.09% conversion outcome coverage and approximately £0.89bn in collected receipts.
- **Browsing activity and sales intent told different stories.** The browsing-heavy group had a property views index of 282 and an enquiries index of 16, against a reference of 100. This supports testing automated follow-up and escalating to an agent when customers show stronger intent.
- **Renters and corporate tenants showed strong conversion.** The combined higher-budget renter and corporate tenant group recorded 36.60% customer conversion with 62.09% outcome coverage. This gives the lettings team a group to investigate for faster viewing and application support.

## Report pages

### 1. Executive Overview

Summarises customer count, lead volume, customer conversion, recorded transactions and collected receipts. The screenshot shows several model candidates together. Select one candidate in the interactive report to interpret its segment rankings.

![Executive Overview with KPI cards and segment rankings](customer-executive-overview.png)

### 2. Segment Deep Dive

Compares sessions, property views, enquiries and recorded viewings against a reference of 100. The page also explores demand by purchase-price band, property region and property type, and shows conversion coverage alongside segment priority.

![Segment Deep Dive with behaviour indices, demand by price and region, and priority tiers](segment-deep-dive.png)

### 3. Sales Pipeline and Agents

Shows lead stages, lead volume by agent and recorded lead conversion. A segment table connects leads to recorded transactions and collected receipts.

![Sales Pipeline and Agents report with lead stages, agent workload and segment outcomes](sales-pipeline%26agent.png)

### 4. Payments and Lettings

Shows payment status, collected receipts by payment type, transactions by finance type and customer interest by monthly rent band. The report shows a median agreed monthly rent of about £1,510.

![Payments and Lettings report with payment status, rent bands and finance types](payment-lettings.png)

## Repository contents

This repository contains static report previews, aggregate model evidence and project documentation. The proposed CRM routing, tailored campaign test and monitoring schedule are described in the case study.
