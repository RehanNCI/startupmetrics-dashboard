## KeyVibe Startup Metrics Dashboard

This is a Business Intelligence dashboard for my MSc Entrepreneurship assignment, tracking the launch of KeyVibe’s personalized smart car key fobs. It’s built with HTML, CSS, and JavaScript, using localStorage to save data across page refreshes. The dashboard lets you add monthly metrics like MRR (from fob sales), new customers, churn, expenses, and cash balance, then shows them in a clean table. You can delete entries and see KPIs like Total Revenue, Average Burn Rate, Runway, and CAC, with red/green colors to flag issues (e.g., high CAC). It’s responsive, so it looks good on any screen, and shows a realistic launch with growing sales but rising costs.

## How to Use
1. Open the live site: [KeyVibe Dashboard](https://rehannci.github.io/startupmetrics-dashboard/).
2. Or, download `index.html` and open it in a browser (Chrome/Firefox tested).
3. Enter data in the form (e.g., “Jan 2025”, MRR, etc.), hit “Add Entry.”
4. Check the table and KPIs; delete entries if needed.
5. Refresh to confirm data persists via localStorage.

## Features
- Tracks launch metrics for KeyVibe’s custom keys.
- KPIs: Total Revenue, Avg Burn Rate, Runway, CAC.
- Color-coded alerts (red for high CAC > $50, low Runway < 6 months).
- Responsive design, form validation, clean layout.
- Supports Descriptive BI (historical trends) and Prescriptive BI (actionable alerts).

## Setup
- Clone this repo: `git clone https://github.com/RehanNCI/startupmetrics-dashboard.git`
- Open `index.html` locally or visit the live URL.
- No dependencies needed; all code is in one file.

## Assignment Context
Built for the Business Intelligence (MSCENT) Individual Assessment (Oct 2025). Helps KeyVibe hit 10% of the $5B key market by optimizing pricing and marketing with data-driven insights.