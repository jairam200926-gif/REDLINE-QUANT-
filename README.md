# REDLINE QUANT

[![Live demo](https://img.shields.io/badge/Live-Demo-red)](https://redline-quant-1.onrender.com)

REDLINE QUANT is an educational quantitative trading platform for researching Indian and US equities. It combines a backtest terminal, a 60-day intraday strategy lab, market search, CSV/Excel reports, and live TradingView chart integration.

**Live application:** https://redline-quant-1.onrender.com

## Features

- **Backtest terminal** — Run configurable moving-average crossover strategies against historical daily data.
- **Performance analytics** — Compare strategy and benchmark returns, including Sharpe ratio, win rate, trade count, and maximum drawdown.
- **Strategy Lab** — Analyze the latest 60 days of 15-minute data with SMA 20/SMA 50, daily/weekly summaries, and downloadable reports.
- **Market search** — Search curated NSE/BSE and US instruments, with broader Yahoo Finance search results.
- **Live charts** — Display the selected instrument in TradingView.
- **Local data cache** — Reuse downloaded OHLCV data stored in `data/`.

## Technology

- **Backend:** Python, FastAPI, Uvicorn
- **Data:** pandas, NumPy, yfinance
- **Backtesting:** Custom moving-average crossover engine
- **Reporting:** openpyxl
- **Frontend:** Vanilla HTML, CSS, and JavaScript
- **Charts:** TradingView embedded widget

## Project structure

```text
app/
  main.py                 # FastAPI application and API routes
  api/                    # Market search and request schemas
  analysis/               # Intraday Strategy Lab analysis and reporting
  backtesting/            # Crossover engine and performance metrics
  services/               # Yahoo Finance loading and intraday analysis
frontend/
  index.html              # Single-page interface
  app.js                  # API calls and UI state
  styles.css              # Interface styles
data/                     # Cached market data and generated job reports
test_phase*.py            # Phase-specific backtest and API checks
```

## Local setup

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/jairam200926-gif/REDLINE-QUANT-.git
cd REDLINE-QUANT-
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Start the FastAPI backend:

```bash
uvicorn app.main:app --reload
```

The API will be available at `http://127.0.0.1:8000`. Interactive API documentation is available at `http://127.0.0.1:8000/docs`.

Serve the frontend separately:

```bash
python -m http.server 5500 --directory frontend
```

Open `http://127.0.0.1:5500`.

> The frontend is configured to call the hosted Render API by default in `frontend/app.js`. To use the local backend, set `API_BASE` in that file to `http://127.0.0.1:8000`.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Health/status response |
| `GET` | `/api/market/search?q=AAPL` | Search for instruments |
| `GET` | `/api/market/history/{ticker}` | Return historical daily records |
| `POST` | `/api/v1/backtest` | Run a moving-average crossover backtest |
| `POST` | `/api/v1/strategy-lab` | Run 60-day intraday Strategy Lab analysis |
| `GET` | `/api/v1/strategy-lab/download/{job_id}/csv` | Download the intraday CSV report |
| `GET` | `/api/v1/strategy-lab/download/{job_id}/excel` | Download the Excel analysis |

Example backtest request:

```bash
curl -X POST "http://127.0.0.1:8000/api/v1/backtest" \
  -H "Content-Type: application/json" \
  -d '{
    "symbol": "AAPL",
    "start_date": "2021-01-01",
    "end_date": "2023-12-31",
    "initial_capital": 10000,
    "short_window": 20,
    "long_window": 50,
    "commission": 0.001,
    "slippage": 0.0005
  }'
```

## Historical data and caching

Daily history is downloaded through yfinance and cached as CSV files under `data/`. The cache filename includes the ticker, date range, and interval. Strategy Lab reports are generated under `data/jobs/<job-id>/` and include intraday CSV and Excel workbooks.

Yahoo Finance availability and rate limits may affect live requests. Sample CSV data is included for several stocks, but results depend on the selected date range and market data provider.

## Checks

Run the API and backtest scripts directly:

```bash
python test_phase7.py
python test_phase5.py
python test_phase6.py
```

## Deployment

The application is hosted on Render. Deploy the FastAPI backend with Uvicorn as the web process. The static frontend can be hosted separately or served from a compatible static hosting service.

For the frontend, update `API_BASE` in `frontend/app.js` to the public backend URL. Keep CORS configuration appropriate for the deployed frontend origin.

## Disclaimer

REDLINE QUANT is provided for education and research only. It does not provide investment advice or execute real trades. Backtests use simplified assumptions and are not predictive of future performance.
