# MomentumPro — S&P 500 Momentum Investing Engine

A complete momentum investing web app built with vanilla HTML, Bootstrap-class CSS, and the Twelve Data API. Deploy to Netlify in minutes.

## Pages

| Page | Description |
|------|-------------|
| **Dashboard** | Live overview — top movers, sector breakdown, P&L summary |
| **Scanner** | Real-time scan of 50 S&P 500 stocks ranked by momentum score |
| **Signals** | Entry/exit signals with full condition breakdown |
| **Portfolio** | Position tracker with live P&L and stop loss monitoring |
| **Settings** | API key manager + strategy parameter reference |

## Strategy Logic

| Parameter | Value |
|-----------|-------|
| Universe | S&P 500 (50 stocks) |
| Rank method | Volatility-adjusted momentum (20/60/126/252-day returns) |
| Portfolio size | 20 stocks |
| Exit rank threshold | > 40 |
| Rebalance | Monthly (Day 1) |
| Lookback | 252 days |
| Chart type | Point & Figure (3% box × 3 reversal, daily close) |
| Entry — RSI | RSI(7-column) > 50 |
| Entry — MA | Above 200-day SMA |
| Entry — Breakout | Within 10% of 52-week high |
| Entry — Retracement | ≤ 50% |
| Market filter | Renko 1% close — SPY D-Smart ≥ 80 (bullish = entries allowed) |
| Stop loss | 20% from entry price |
| Relative strength | vs. S&P 500 (SPY) |

## Setup

### 1. Get Twelve Data API keys

Sign up free at https://twelvedata.com — you can have up to 5 keys across multiple accounts for rotation.

### 2. Deploy to Netlify

**Option A — Drag & drop (quickest)**
1. Zip the entire folder
2. Go to https://app.netlify.com
3. Drag the zip to "Deploy manually"
4. Done — your site is live

**Option B — GitHub**
1. Push this folder to a GitHub repo
2. Connect repo to Netlify
3. Build command: (leave empty)
4. Publish directory: `.`
5. Deploy

### 3. Enter your API keys

1. Open your deployed site
2. Go to **Settings**
3. Paste each Twelve Data key into the Key 1–5 slots
4. Click **Save Keys**
5. Click **Test** next to each key to verify

### 4. Run your first scan

1. Go to **Scanner**
2. Click **Run Scan**
3. The engine fetches live data for 50 stocks, rotates across your 5 keys
4. Results ranked by momentum score appear in real time
5. Stocks meeting all entry conditions show a green **Entry** badge

## Rate limits

Twelve Data free tier: 8 requests/minute per key. With 5 keys rotating, you get ~40 requests/minute — enough to scan 50 stocks in roughly 90 seconds.

## Files

```
momentum-app/
├── index.html          ← Single-page app (all 5 pages)
├── netlify.toml        ← Netlify config + security headers
├── assets/
│   ├── css/
│   │   └── style.css   ← Design system + all page styles
│   └── js/
│       ├── core.js     ← API manager, strategy engine, state
│       └── ui.js       ← Page renderers, tables, charts
└── README.md
```

## Customising the strategy

Edit the `STRATEGY` object in `assets/js/core.js`:

```js
const STRATEGY = {
  portfolioSize: 20,       // max positions
  exitRankThreshold: 40,   // exit if rank drops below this
  stopLossPercent: 20,     // % stop loss from entry
  rsiPeriod: 7,            // RSI period (columns)
  rsiThreshold: 50,        // RSI entry threshold
  dsmartThreshold: 80,     // D-Smart market filter level
  retracementMax: 50,      // max retracement % allowed
  lookbackDays: 252,       // momentum lookback
};
```
