# Methodology and Validation

## Decision This Demo Supports

Read the workforce and engagement picture for an invented company: headcount, joiners and leavers, turnover, demographics, teams, hiring, new-joiner feedback and the annual survey, with filters and drill-downs, so people decisions start from consistent definitions.

## Definitions and Measures

- **Headcount.** People on the books at month end: joined on or before the last day of the month and not yet left.
- **Joiners and Leavers.** Joiners started in the month; leavers had their last working day in it. People still serving notice and withdrawn resignations are not leavers. Net hire = joiners − leavers.
- **Notice and Retention.** Serving notice = resigned and still working at the date shown. Retained = a resignation withdrawn after a counter-offer, counted in the month it was withdrawn.
- **Turnover.** Monthly = leavers ÷ month-end headcount. By default the monthly rates are added up over the period (not leavers ÷ average headcount); the toggle switches to leavers ÷ average headcount. Annualised = the period figure scaled up to a full year (times twelve, divided by the months in the period).
- **Tenure and Experience.** Tenure = years since joining. Experience = years before joining plus tenure, banded Entry (under 2), Junior (2–5), Mid (5–8), Senior (8–12) and Principal (12+).
- **Age.** Each person carries only an age band at the data cut-off (under 25, 25–34, 35–44, 45–54, 55+), never a birth date or birth year.
- **Offer Acceptance.** Offers accepted and joined ÷ offers extended in the period. Declined includes offers accepted and then turned down.
- **Net Score.** For 1–5 questions: promoters score 5, passives 4, detractors 1 to 3. Net score = promoter % − detractor %, so it can be negative.
- **Favourable Share.** For yes/no questions: the share giving the good answer for that question (Yes for most, No for "faced challenges").
- **New-Joiner Response Rate.** Responses ÷ invited, per check-in. Invited = joiners whose 30, 60 or 90-day date fell in the period, minus people who had left and one team outside the programme.
- **Annual Survey.** Per question: (agree + strongly agree) % − (disagree + strongly disagree) %. Theme = average of its questions; overall = average of the themes. Participation = participants ÷ eligible headcount; eligible = on the books on survey day with at least 90 days of service.
- **Small Groups.** Any feedback, survey or share figure based on fewer than 5 answers or people is hidden and shown as "n<5".

## Walkthrough

1. On **Overview**, read headcount, movement and the monthly turnover rate against the invented target band.
2. Open **Demographics** for the position at the end of the selected period, and **Teams** to drill from department to team and experience band.
3. Use **Hiring Snapshot** for the funnel, hire mix, offer acceptance and decline reasons.
4. On **New-Joiner Feedback**, read the heatmap of every rated question by month at 30, 60 and 90 days.
5. On **Annual Survey**, compare net satisfaction by theme, participation and suggestion themes.
6. Change one filter at a time so the effect is traceable.

## Data and Limits

- **Synthetic data only.** The company, its teams, people counts, answers and every chart are made up by a script with a fixed seed: an invented mid-sized technology company with 1,006 people on the books at Oct-26, history from Jan-19 and month detail from Jan-23. Nothing describes a real employer or real results. People appear only as counts; no individual is listed.
- **Filter Scope.** Hiring funnel counts are kept per department and year, so some filters do not apply there. Survey answers carry only department and location, so the team, grade, gender and experience filters do not apply on the Annual Survey tab (a team filter narrows to its department).
- **How it was built.** These reports were designed and built by hand in Excel and PowerPoint between 2022 and 2025, with no AI. This browser demo re-creates their method on synthetic data.

## Technical Notes

Start a local static server as shown in the README. The entry point is `index.html`, with no back-end service. Filters and toggles recalculate the page in the browser. The page may request the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to the browser.
