# tradewindow
TradeWindow is a sleek, full‑stack web app—powered by a Python FastAPI backend and a React + TypeScript frontend—that applies Kadane’s algorithm to historical stock data to pinpoint and visualize your optimal buy‑low/sell‑high window in an interactive chart, all deployable to Vercel and Heroku for instant, portfolio‑ready demos.

## Setup
Dependencies are not committed. Install them after cloning, or after pulling the commit that removed them:

```bash
cd frontend && npm ci
cd ../backend && python3 -m venv venv && venv/bin/pip install -r requirements.txt
```
