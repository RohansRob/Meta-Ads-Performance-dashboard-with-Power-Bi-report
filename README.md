# Instagram & Facebook Ad Performance Dashboard

An interactive Power BI dashboard that analyses paid social campaign performance across **Instagram and Facebook**: reach, engagement, click-through, conversion and budget, broken down by platform, ad format, audience and time.

![Dashboard preview](images/dashboard_overview.png)
<!-- Add a full-page screenshot of the dashboard here -->

---

## Business Problem

A performance marketing team running paid campaigns on Meta platforms needs to answer:

- Which **ad formats** (Image, Video, Stories, Carousel) drive the most clicks and purchases?
- How do **Facebook and Instagram** compare on CTR, engagement and conversion?
- Which **age groups, genders and countries** respond best?
- **When** (day, week, hour) is the audience most active?
- How is **budget** spread across campaigns?

This dashboard turns raw ad-event logs into answers to these questions.

---

## Dataset

Four related CSV tables (see [`data/`](data/)):

| Table | Rows | Description |
|---|---|---|
| `ad_events` | 400,000 | Every user interaction: Impression, Click, Like, Comment, Share, Purchase (with timestamp, day of week, time of day) |
| `ads` | 200 | Ad-level attributes: platform, ad type, target gender, target age group, target interests |
| `campaigns` | 50 | Campaign name, start/end date, duration, total budget |
| `users` | ~9,800 | User gender, age, age group, country, location, interests |

- **Period covered:** 7 May 2025 – 6 Aug 2025
- **Platforms:** Facebook (127 ads), Instagram (73 ads)
- **Source:** *[add where the data comes from, e.g. Kaggle link or "synthetic practice dataset"]*

---

## Data Model

Star-style model with `ad_events` as the fact table:

```
campaigns (1) ──< ads (1) ──< ad_events >── users
                                   │
                            Calender (date table)
                            Select Case (field parameter)
```

- `Calender` is a DAX date table built from `MIN`/`MAX` of the event date.
- `Select Case` is a **field parameter** that lets the viewer switch every chart between Impressions, Clicks, Comments, Shares, Purchases and Engagements.

*(Add a screenshot of the Model view as `images/data_model.png`.)*

---

## Key Metrics (DAX)

| Measure | Definition |
|---|---|
| **Impressions** | Count of events where `event_type = "Impression"` |
| **Clicks** | Count of `Click` events |
| **Shares / Comments / Purchases** | Count of the respective event types |
| **CTR** | `Clicks / Impressions` |
| **Engagements** | `Clicks + Shares + Comments` |
| **Engagement Rate** | `Engagements / Impressions` |
| **Conversion Rate** | `Purchases / Clicks` |
| **Total Budget** | `SUM(campaigns[total_budget])` |
| **Avg. Budget per Campaign** | `Total Budget / number of campaigns` |

```DAX
CTR = DIVIDE([Clicks], [Impressions], 0)
Engagement Rate = DIVIDE([Engegements], [Impressions], 0)
Conversion Rate = DIVIDE([Purchases], [Clicks], 0)
```

---

## Dashboard Features

- **KPI cards:** Impressions, Clicks, Shares, Comments, Engagement Rate, Total Budget, Avg. Budget per Campaign
- **Dynamic metric selector:** one click switches the trend, gender and hourly charts to a different metric
- **Weekly trend:** combo chart of the selected metric by week, split by ad type
- **Hourly activity:** stacked area chart showing when users interact
- **Audience analysis:** donut by target gender, column chart by age group
- **Geography:** map of users by country and location
- **Ad type table:** CTR, Engagement Rate and Conversion Rate side by side for Image, Video, Stories and Carousel
- **Slicers:** Platform, Month

---

## Key Findings

Headline numbers across the full period:

| Metric | Value |
|---|---|
| Impressions | 339,812 |
| Clicks | 40,079 |
| Overall CTR | ~11.8% |
| Engagement Rate | ~13.6% |
| Conversion Rate (Purchase / Click) | ~5.1% |
| Total campaign budget | ~$2.54M across 50 campaigns |

What stands out:

1. **Facebook carries the volume:** it has about 64% of ads and 64% of impressions, and converts slightly better (5.2% vs 4.8% on Instagram).
2. **Stories convert best (5.3%)** and also deliver the most impressions. Image ads convert worst (4.7%) despite similar CTR.
3. **CTR is almost identical across formats (~11.7–11.9%)**, so the difference is in what happens *after* the click, which points to landing page and offer quality rather than creative alone.
4. **The 25–34 and 18–24 age groups make up most of the audience**, so budget allocation should be tested against them first.

> *Edit these to match what you want to emphasise, and add 2–3 recommendations of your own (see below).*

---

## Recommendations

- Shift a test budget toward **Stories** and measure cost per purchase.
- Investigate the **click-to-purchase drop-off** on Image and Instagram ads (landing page, offer, checkout).
- Add **cost metrics** (CPC, CPA, ROAS) to see true efficiency rather than engagement alone.

---

## Tools Used

- **Power BI Desktop:** data modelling, DAX, visualisation
- **Power Query:** data loading and type transformation
- **DAX:** measures, calendar table, field parameter

---

## Repository Structure

```
├── README.md
├── Instagram_Fb_Analysis_project.pbix
├── data/
│   ├── ad_events.csv
│   ├── ads.csv
│   ├── campaigns.csv
│   └── users.csv
├── images/
│   ├── dashboard_overview.png
│   └── data_model.png
└── docs/
    └── insights_summary.pdf
```

## How to Use

1. Clone the repo
2. Open the `.pbix` file in **Power BI Desktop**
3. If prompted, update the data source path: *Home → Transform data → Data source settings* → point to the `data/` folder

---

## Author

**Rohan Singh Rawat**
[LinkedIn](#) · [Email](#) · [Portfolio](#)
