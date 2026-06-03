# Meridian Advisory — AI Financial Intelligence

> A fully automated financial consulting platform powered by Claude AI. Input your balance sheets and get instant analysis, decision recommendations, forecasts, and a personal CFO-level advisor — all running locally in your browser.

---

## Features

### Automated Analysis Pipeline
Every time you save a balance sheet period, three Claude API calls fire in parallel and populate the entire app — no buttons to click, no questions to ask.

| Tab | What auto-generates |
|-----|-------------------|
| **Dashboard** | Health score (0–100 with letter grade), 8 key metric cards, signal strengths/risks, priority action, trend charts |
| **Decisions** | Yes/No/Caution verdicts for: Hire Employees, Purchase Inventory, Expand Operations, Take On Debt, Capital Expenditure |
| **Forecast** | Projected balance sheet for next 2 quarters with assumptions, revenue/income bar chart |

### Balance Sheet Input
- Add unlimited historical periods (quarters, years, months)
- All major line items: current/non-current assets, current/non-current liabilities, shareholders' equity, revenue, net income, operating cash flow
- Live totals bar (assets, liabilities, equity, current ratio) updates as you type
- Periods persist in `localStorage` — your data survives page refreshes
- Edit or delete any period at any time; analysis re-runs automatically

### Ask Anything (Chat)
- Full conversational advisor backed by all your financial data
- Quick-access chips: full health breakdown, revenue drop scenarios, capital structure, risk exposure, ratio benchmarking
- Conversation history maintained per session

### Trend Charts
- Line chart: Total Assets, Total Liabilities, Revenue, Net Income across all periods
- Bar chart: Historical + projected Revenue and Net Income with forecasted periods shown as lighter bars

### Export
- Export all periods + latest analysis to a timestamped JSON file

---

## Setup

### 1. Get an Anthropic API Key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account or sign in
3. Navigate to **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-api03-...`)

> **Cost note:** Each full analysis triggers 3 Claude Sonnet API calls (~1,000 tokens each). At current pricing this is approximately $0.01–0.03 per analysis.

### 2. Run the App

**Option A — Open locally (quickest)**
```bash
git clone https://github.com/YOUR_USERNAME/meridian-advisory.git
cd meridian-advisory
open index.html   # macOS
# or double-click index.html in your file explorer
```

**Option B — GitHub Pages (share with others)**
1. Push to GitHub
2. Go to your repo → Settings → Pages
3. Set source to `main` branch, `/ (root)`
4. Your app is live at `https://YOUR_USERNAME.github.io/meridian-advisory`

**Option C — Any static host**
Works on Netlify, Vercel, Cloudflare Pages, or any static file host. Just drop `index.html` in.

### 3. Enter Your API Key
On first launch, Meridian will prompt you for your Anthropic API key. The key is stored in your browser's `localStorage` and is **never sent anywhere except directly to `api.anthropic.com`**.

---

## Usage Guide

### Adding Your First Balance Sheet
1. Click **Balance Sheets** in the sidebar
2. Click **+ Add Period** and enter a label (e.g. `Q1 2024`)
3. Fill in your financial data — as many or as few fields as you have
4. Click **Save & Analyze**

The Dashboard, Decisions, and Forecast tabs will populate automatically within a few seconds.

### Adding Multiple Periods
Add periods chronologically for best trend analysis. More periods = better forecasting. The app handles 2–12+ periods well.

### Interpreting the Dashboard
- **Health Score:** 80–100 = strong, 60–79 = adequate, 40–59 = weak, below 40 = critical attention needed
- **Current Ratio:** ≥ 2.0 is healthy; below 1.0 means current liabilities exceed current assets (liquidity risk)
- **Debt/Equity:** ≤ 1.0 is conservative; above 2.0 signals high leverage

### Decisions Tab
Each card shows a verdict (✓ Recommended / ✗ Not Recommended / Use Caution) with a one-sentence reason grounded in your actual numbers. Refresh by clicking Re-analyze on the Dashboard.

### Forecast Tab
Two projected quarters based on trends detected in your data. Lighter bars on the chart = projected. Assumptions are listed below the charts.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML/CSS/JS — zero build tools |
| AI | Anthropic Claude Sonnet (`claude-sonnet-4-20250514`) via REST API |
| Charts | [Chart.js 4.4.0](https://www.chartjs.org/) via CDN |
| Fonts | [DM Sans + Playfair Display + DM Mono](https://fonts.google.com) via Google Fonts |
| Storage | Browser `localStorage` (API key + period data) |
| Hosting | Any static file host — GitHub Pages recommended |

No Node.js, no build step, no backend. Just open `index.html`.

---

## Project Structure

```
meridian-advisory/
└── index.html          # Entire app — self-contained single file
└── README.md           # This file
└── LICENSE             # MIT License
```

---

## Security & Privacy

- Your API key is stored only in your own browser's `localStorage`
- Your financial data never leaves your browser (except the balance sheet numbers sent to Claude for analysis)
- No database, no server, no accounts
- To revoke access: clear your browser's localStorage or go to Settings → update/remove key

---

## Customization

Everything is in one file. Common customizations:

**Change the AI model** — find `claude-sonnet-4-20250514` and replace with another model string.

**Adjust analysis prompts** — search for `callClaude([{role:'user',content:` in the script to find the three analysis prompts (health, decisions, forecast). Edit them to match your industry or preferences.

**Add more decision categories** — in the `renderDecisions()` function, add entries to the `items` array and include them in the decisions JSON prompt.

**Change color scheme** — all colors are CSS variables at the top of the `<style>` block.

---

## Disclaimer

Meridian Advisory is a tool for informational purposes only. It is not a substitute for advice from a licensed CPA, CFO, or financial advisor. Do not make major financial decisions based solely on AI-generated analysis. Always verify with qualified professionals.

---

## License

MIT License — free to use, modify, and distribute. See [LICENSE](LICENSE).

---

*Built with [Anthropic Claude](https://anthropic.com)*
