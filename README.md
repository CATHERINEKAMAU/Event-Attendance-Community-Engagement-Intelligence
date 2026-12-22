# Event Attendance & Community Engagement Intelligence

Why do people register for community events and then not show up? This business intelligence case study looks at attendance, retention and event performance for **CSYEN** (Community Sports & Youth Engagement Network), a fictional Kenyan community sports organisation.

> **Note:** The data is synthetic and was generated in Python. The project shows an end-to-end analysis workflow, not findings about a real organisation.

![Executive overview dashboard](visuals/executive_community_dashboard_page1.png)

## Key findings

- **The bigger drop-off comes after the first event.** 30.0% of attendees came only once, while 10.3% of people who registered for an event that went ahead never attended any.
- **Sports draw the strongest turnout.** Football (75.3%) and netball (72.7%) tournaments lead. Community networking events trail at 49.6%.
- **Almost a third of eligible registrations are no-shows.** Attendance is 62.5%, no-shows 31.8% and participant cancellations 5.6%.

## The business problem

CSYEN runs tournaments, youth training, outreach and workshops across six counties. Registration numbers look healthy, but uneven attendance makes it hard to plan venues, staffing and outreach spend. Management wants to know why people don't show up, which events and locations perform best, whether participants return, and whether attendance can be forecast.

## Headline numbers

| Measure | Result |
|---|---|
| Participants / events / registrations | 1,400 / 180 / 5,000 |
| Attendance rate (excluding cancelled events) | 62.5% |
| Attendees who came 2+ times | 70.0% (753 of 1,076) |
| All participants who attended 2+ times | 53.8% |
| 180-day retention (cohort of 573) | 74.9% |
| Average capacity utilisation | 31.4% |
| Events cancelled by the organisation | 8.3% (15 of 180) |

No-shows were also slightly lower for people who registered within a week of the event (27.9%) than for those who registered 15 to 45 days ahead (about 33%).

## Recommendations

1. Follow up with first-time attendees and invite them to a specific next event.
2. Send reminders to people who register more than two weeks ahead.
3. Review the format of networking events and career workshops.
4. Find out why the organisation cancels events.
5. Reach out to the 134 participants in the at-risk / lapsed segment.
6. Compare planned capacity with past turnout before booking venues.

## Forecast

I tested two simple methods on the last three months of data. A linear trend had a lower average error than a three-month moving average (88 vs. 101 attendees per month), but their percentage errors were almost the same (about 35%). Treat the forecast as a rough direction only.

## Dashboard

The Power BI file is in [`dashboard/`](dashboard/). The executive overview is shown at the top of this page.

### Retention and engagement

How often people come back, and which engagement segment they fall into.

![Retention and engagement dashboard](visuals/executive_community_dashboard_page3.png)

### Event performance and forecast

Top events, capacity utilisation by category, and actual against forecast attendance.

![Event performance and forecast dashboard](visuals/executive_community_dashboard_page2.png)

## Tools

Python (pandas, NumPy, Matplotlib, Seaborn) in Google Colab, and Power BI Desktop with DAX.

## Repository guide

- [`notebooks/`](notebooks/): data generation, cleaning, analysis and forecasting
- [`data/processed/`](data/processed/): cleaned tables and summary outputs
- [`dashboard/`](dashboard/): Power BI file
- [`visuals/`](visuals/): charts and dashboard screenshots

## Limitations

- The attendance differences between event categories were built into the data generator, so the analysis is recovering patterns I designed.
- The upward attendance trend is largely a result of how the data was generated: participants join over time and can only register after joining. This affects the forecast.
- Low capacity utilisation also reflects the generator, which spreads 5,000 registrations across 180 events.
- There are 105 cases of the same person registered more than once for the same event. These have not been removed.
- Postponed events include 134 records marked as attended, which needs correcting.
- The relationships with lead time, category and location are associations, not proof of cause.

**Catherine Kamau**
