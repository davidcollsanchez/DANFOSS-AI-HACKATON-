# Cross-Sell Intelligence App

A full dashboard + AI chatbot for exploring cross-sell opportunities.
All prices and revenue figures are in **Danish Crowns (DKK)**.

## How to run

Open a terminal in this folder and run:

```bash
python -m http.server 5000
```

Then open: **http://localhost:5000**

If port 3000 is blocked, try 5000, 7000, or 9000.

> **VS Code tip:** Right-click `index.html` → "Open with Live Server"

## What's inside

```
sales-app-v3/
├── index.html     ← Full app (dashboard + chatbot + predictions + email)
├── data/
│   └── data.json  ← Pre-processed cross-sell opportunity data
└── README.md
```

## Features

### Dashboard (4 views)
- **Overview** — Revenue by customer type, top products, compatibility score distribution
- **Opportunities** — Filterable table (by source, customer type, application, product). Paginated.
- **Segments** — Donut + bar chart breakdown, segment summary table
- **🔮 Predictions** — Purchase prediction engine from Databricks sequential pattern analysis

### 🔮 Predictions View (NEW)
Powered by the Databricks `purchase_predictions` table. Shows which customers are likely to buy which product next, based on historical purchase sequences.

- Month-grouped timeline with overdue / due-soon / upcoming colour coding
- Per-prediction detail panel with purchase timeline and cross-sell recommendations
- Filter by company, product, timeframe, confidence level
- To use real data: replace the `PREDICTIONS_DATA` array in index.html with your exported JSON from `default.purchase_predictions`

### ✉ Email Campaigns
AI-generated outreach emails for top cross-sell targets. Requires EmailJS setup (see in-app guide).

### AI Chatbot
Ask anything in natural language about the cross-sell data.

## Scoring logic

- **Compatibility score** = (P(B|A) + P(A|B)) / 2
- **Priority** = expected_revenue × multiplier based on compatibility bracket
  - ≥ 90% → ×1.8 | ≥ 80% → ×1.6 | ≥ 70% → ×1.4 | ≥ 60% → ×1.2 | otherwise → ×1.0
