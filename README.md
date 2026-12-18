# Workforce Analytics Dashboard

Headcount, joiners and leavers, turnover and engagement survey results for a whole company, with filters and drill-downs.

<p align="center">
  <a href="https://athar-karim.github.io/workforce-dashboard/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/People%20Analytics-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: People Analytics">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/workforce-dashboard/"><img src="https://athar-karim.github.io/img/workforce-dashboard.png" alt="Workforce Analytics Dashboard live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/workforce-dashboard/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

HR teams rebuild the same headcount and turnover slides every month by hand, and engagement results sit in a separate deck that never meets the workforce numbers. This dashboard puts headcount movement, turnover, new-joiner feedback and the annual survey on one page, with filters down to team level.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Overview** | Headcount, joiners, leavers, net hire, annualised turnover, offer acceptance, new-joiner net score and survey net satisfaction, each compared with last year. |
| **Headcount and Movement** | Year-end headcount by region back to 2019, joiners and leavers by month, and a monthly table by segment with CSV export. |
| **Turnover** | Monthly turnover by segment against a target band, with a choice between the sum of monthly rates and leavers ÷ average headcount. |
| **Demographics** | Gender split and average tenure by location, age × tenure and experience mix by department. |
| **Teams** | Departments and teams by experience band, joiners, leavers, net hire, leaver reasons and a retention watch. |
| **Hiring Snapshot** | Hiring funnel, hire mix, offer acceptance by year, offers by department and decline reasons. |
| **New-Joiner Feedback** | New-joiner feedback at 30, 60 and 90 days, a heatmap of every rated question by month, and joining cohorts followed over time. |
| **Annual Survey** | Net satisfaction by theme, participation, suggestion themes, benefits, what keeps people here, and engagement events. |

**Screens in the Demo:** Overview · Demographics · Teams · Hiring Snapshot · New-Joiner Feedback · Annual Survey

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Headcount** | Headcount, including year-end headcount by region back to 2019, compared with last year. |
| **Joiners, Leavers and Net Hire** | Joiners and leavers by month and the resulting net hire. |
| **Annualised Turnover** | Turnover on an annualised basis, with monthly turnover by segment against a target band. |
| **Offer Acceptance Rate** | Offers accepted and joined divided by offers extended, overall and by year. |
| **New-Joiner Net Score** | Feedback score from new joiners at 30, 60 and 90 days. |
| **Survey Net Satisfaction** | Net satisfaction from the annual survey, overall and by theme, with participation. |

## How It Works

```text
workforce-analytics-dashboard/
├── index.html      # the whole demo: synthetic data, calculation logic, charts and interface
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md       # this file
├── LICENSE         # MIT licence
└── screenshot.png  # earlier static screenshot (the README hero now uses the live site thumbnail)
```

- **One self-contained file.** All data, logic and charts live in `index.html`; there are no external scripts, packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/workforce-analytics-dashboard.git
cd workforce-analytics-dashboard
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html`, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic, generated by a script with a fixed seed. The companies, clients, people and currencies are invented, and nothing describes a real employer or real results.
- **How it was built.** Designed and built by hand in Excel (no AI); browser demo adapted to run on synthetic data.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
