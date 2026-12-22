# Event Attendance & Community Engagement Intelligence

A business intelligence case study built for **CSYEN** (Community Sports & Youth Engagement Network), a fictional Kenyan community sports organisation. This project investigates the gap between event registrations and actual attendance, measures participant retention, ranks event performance, and forecasts future attendance to support management decision-making.

> **Note:** This is a portfolio case study built on a synthetic dataset. It demonstrates an end-to-end business analysis and BI workflow, not findings about a real organisation.

## The Business Problem

CSYEN runs sports tournaments, youth training, community outreach and workshops across six Kenyan counties. Registration numbers look healthy, but actual attendance is inconsistent, making it hard to plan venues, staffing and outreach investment. Management needed to understand why people register but don't show up, which events and locations perform best, whether participants return, and whether future attendance can be forecast.

## What This Project Covers

- Business requirements definition and KPI framework
- A realistic synthetic relational dataset (1,400 participants, 180 events, 5,000 registrations, ~17 months)
- Data quality assessment and cleaning in Python
- Exploratory analysis of attendance, retention, no-show drivers and event performance
- A simple, honestly-evaluated attendance forecast (moving average vs. linear trend)
- A 3-page interactive Power BI dashboard
- A written management report with specific, prioritised recommendations

## Tools Used

- **Python** (Pandas, NumPy, Matplotlib, Seaborn) in Google Colab, for data generation, cleaning, analysis and forecasting
- **Power BI Desktop**, for the interactive dashboard and DAX measures
- **Microsoft Word**, for the final management report

## Dataset

Four linked tables: Participants, Events, Registrations (the core fact table) and Engagement (a derived participant-level summary). Full column definitions are in `data/processed/data_dictionary.csv`.

## Key Findings

- **62.4%** overall attendance rate, against a **31.7%** no-show rate
- Football and netball tournaments draw the strongest crowds (71-76% attendance); community networking events lag at 46.5%
- **52.1%** of participants attend 2+ events, and **74.9%** of a tracked cohort return within 180 days of their first event, meaning retention is strong once someone engages
- **24.4%** of everyone who registers never attends a single event; this is the organisation's biggest opportunity area, larger than post-first-event dropout
- Events run at only **31.2%** average capacity utilisation, suggesting capacity is often planned well above realistic turnout
- A simple linear trend forecast outperforms a flat moving average for predicting monthly attendance, though both carry a ~35% margin of error due to genuine month-to-month volatility in the data

## Dashboard

The Power BI file (`dashboard/EVENTS_INTELLIGENCE_DASHBOARD.pbix`) has three pages:

1. **Executive Overview** - headline KPIs, monthly registration vs. attendance trend, attendance by category and location, participant segments
2. **Retention & Engagement** - repeat participation and retention rates, participation frequency distribution, engagement segmentation
3. **Event Performance & Forecast** - top performing events, capacity utilisation by category, actual vs. forecast attendance

Screenshots of each page are in `visuals/`.

## Recommendations (Summary)

1. Send reminder messages to first-time registrants, since nearly a quarter never attend at all
2. Set event capacity based on each category and location's historical turnout, rather than a standard default
3. Review the format of underperforming event types (networking events, career workshops)
4. Add reminder touchpoints for registrants who sign up far in advance, since they show a higher no-show rate
5. Investigate the root causes behind the organisation's own event cancellations (8.3% of scheduled events)
6. Launch targeted outreach to the at-risk/lapsed participant segment before they fully disengage

Full detail and supporting evidence for each recommendation is in `reports/CSYEN_Analytical_Report.docx`.

## Limitations

This project uses synthetic data designed to reflect plausible patterns; it illustrates a methodology rather than real organisational results. No-show and dropout associations identified here (lead time, event category, location) are correlational, not causal. The attendance forecast carries a real margin of error and should be read as a directional planning guide rather than a precise prediction.


Catherine Kamau
