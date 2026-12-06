> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

# PurffleCopyBot — Smart Copy Trading Bot

**Mirror the trades of top-performing Hyperliquid traders. The bot scans on-chain leaderboards, combines elite consensus signals, and paper-trades on Binance spot.**

[![Python](https://img.shields.io/badge/python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Hyperliquid](https://img.shields.io/badge/hyperliquid-on_chain-8B5CF6?style=for-the-badge)](https://hyperliquid.xyz)
[![Binance](https://img.shields.io/badge/binance-spot_prices-F0B90B?style=for-the-badge&logo=binance&logoColor=white)](https://binance.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)](LICENSE)

[Screenshots](#-screenshots) · [Features](#-features) · [How It Works](#-how-it-works) · [Backtest Results](#-backtest-results) · [Quick Start](#-quick-start)

</div>

<div align="center">

### ⭐ If you find this useful, starring the repo really helps! &nbsp;·&nbsp; 🌐 [**Live page → purffle.com/purffle-copybot**](https://purffle.com/purffle-copybot/)

</div>


---

## 📸 Screenshots

<div align="center">

![PurffleCopyBot Dashboard](screenshots/dashboard.png)

*Live dashboard showing elite traders, consensus signals, mirrored positions, and real-time P&L*

</div>

<details>
<summary><b>📊 View Backtest Results & Strategy Guide</b></summary>

![Backtest Results](screenshots/backtest-results.png)

*A 2-year backtest across 6 position sizing variants, with detailed risk metrics*

</details>

---

## 🤖 What is PurffleCopyBot?

PurffleCopyBot is a **smart copy-trading bot** that identifies and mirrors the best-performing traders on [Hyperliquid](https://hyperliquid.xyz) — a decentralized perpetuals DEX with fully public on-chain data. When several elite traders agree on a position, the bot opens a paper trade on Binance spot.

### Why Hyperliquid?

Binance has kept its copy-trading leaderboard locked down since 2024 (programmatic access returns 404/403). **Hyperliquid** provides positions and PnL for 38,000+ trader accounts, free to read — no authentication required.

---

## 🔄 How It Works

### 1. Elite Trader Selection (every 6 hours)

Scans the Hyperliquid leaderboard and selects **5 traders** that meet strict criteria:

| Criteria | Threshold |
|----------|-----------|
| All-time ROI | ≥ 100% (proven profitability) |
| Monthly ROI | > 0% (still active) |
| Account value | $50K – $5M (real money) |
| Daily ROI | Within ±20% (no freak days) |

### 2. Consensus Signal Engine (every 5 minutes)

- Fetches each elite trader's open positions on Hyperliquid
- Counts how many elites are long each coin
- When **≥ 2 elites agree**, it paper-opens that coin on Binance spot
- When all elites exit, the bot exits too
- Hard stop-loss at **-10%** per position

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **On-chain intelligence** | Reads real trader positions from Hyperliquid's public API |
| **Consensus signals** | Trades only when multiple elite traders agree |
| **Live dashboard** | Flask UI showing elite traders, signals, positions, P&L |
| **Backtesting suite** | 6 strategies tested across 2 years of historical data |
| **Strategy library** | EMA crossover, mean reversion, momentum breakout, and more |
| **SQLite persistence** | Complete trade log and portfolio snapshots |
| **No API keys** | All data sources are public — zero configuration |
| **3 bot versions** | Copy-trader (v1), standalone strategies (v2, v3) |

---

## 📊 Backtest Results
**2-Year backtest** | 30 sub-$1 USDT pairs | Jun 2024 — Jun 2026 | $100 starting capital

| Variant | Final | ROI | Win Rate | Max DD | Avg Monthly |
|---------|:-----:|:---:|:--------:|:------:|:-----------:|
| **15% size + partial** ⭐ | **$84.17** | -15.8% | 40.9% | **30.4%** | -0.6% |
| 15% size, no partial | $83.84 | -16.2% | 40.9% | 30.5% | -0.7% |
| 25% size | $73.13 | -26.9% | 40.9% | 46.5% | -1.1% |
| Dynamic (10-75%) | $70.59 | -29.4% | 40.8% | 58.4% | -1.1% |
| Dynamic + partial | $74.29 | -25.7% | 40.8% | 58.2% | -0.9% |
| 60% size (aggressive) | $42.53 | -57.5% | 40.4% | 79.5% | -2.8% |

> **Key insight:** Conservative 15% position sizing with partial profit-taking delivers the best risk-adjusted returns (lowest max drawdown at 30.4%). Copy-trading is inherently lagging — smaller positions protect capital while capturing directional alpha.

---

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- Internet connection (Hyperliquid + Binance public APIs)

### Install & Run

```bash
# Clone
git clone https://github.com/Chamanrajragu/purffle-copybot.git
cd purffle-copybot

# Setup
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run copy-trading bot
python purffle_copytrade.py

# Run standalone strategies
python purffle_v2.py
python purffle_v3.py

# Run backtests
python backtest.py
```

Open **http://localhost:12349** for the copy-trader dashboard.

---

## 🤖 Bot Versions

| Version | File | Port | Strategy |
|---------|------|:----:|----------|
| **Copy Trader** | `purffle_copytrade.py` | 12349 | Mirror Hyperliquid elites |
| V2 | `purffle_v2.py` | 12350 | Independent EMA/RSI |
| V3 | `purffle_v3.py` | 12351 | Enhanced multi-strategy |

---

## 📁 Project Structure

```
purffle-copybot/
├── purffle_copytrade.py       # Main copy-trading bot
├── purffle_v2.py              # V2 standalone strategy
├── purffle_v3.py              # V3 enhanced strategy
├── strategies.py              # 6-strategy library
├── backtest.py                # Backtesting engine
├── backtest_v2.py             # V2 backtester
├── screenshots/               # README screenshots
├── requirements.txt           # Python dependencies
└── reports/                   # AI-generated trade reviews
```

---

## ⚠️ Realistic Expectations

> This is **NOT** a magic money printer. It IS a way to ride the coattails of proven traders — with real caveats:
> - **Latency** — We detect positions after they've been held. Worse entry price.
> - **No leverage** — Their 10x perp long becomes our 1x spot.
> - **Selection drift** — Today's top 5 may not be tomorrow's.
> - **Price mismatch** — Perp prices tracked, spot prices executed.

## ⚠️ Disclaimer

> **Paper trading only.** This bot does not execute real trades. Real-money copy trading requires deeper due diligence. Always do your own research.

---

<div align="center">

**Built by [Chaman Raj](https://github.com/Chamanrajragu)**

Part of the **Purffle** ecosystem — PurffleTools · PurffleAI · [Purffle.com](https://purffle.com)

</div>


---

<!-- purffle-ecosystem -->
## 🧩 The Purffle toolset

**PurffleCopyBot** is part of **[Purffle](https://purffle.com)** — a growing set of free, open-source tools built in the open. **If this saved you time, please drop a ⭐ — it genuinely helps the project reach more people!**

| Tool | What it does |
|------|--------------|
| 🔄 **[Claude Multi](https://purffle.com/claude-multi/)** | Run Claude Code with multiple accounts — auto-switch on the 5-hour limit · paid app, from $5/month |
| 📐 **[Purffle Chartwright](https://purffle.com/purffle-chartwright/)** | Desktop chart analysis where the AI cannot invent a price |
| 🎵 **[PurffleGrab](https://github.com/Chamanrajragu/purffle-grab)** | Free Spotify & YouTube downloader — MP3, MP4, 4K |
| 🎥 **[PurffleVision](https://github.com/Chamanrajragu/purffle-vision)** | AI video creation — any topic to a finished video |
| ⚡ **[PurffleShorts](https://github.com/Chamanrajragu/purffle-shorts)** | Autonomous YouTube Shorts generator |
| 📈 **[PurffleTrader](https://github.com/Chamanrajragu/purffle-trader)** | Crypto paper-trading bot — Binance, EMA + RSI |
| 🤖 **[PurffleCopyBot](https://github.com/Chamanrajragu/purffle-copybot)** 👈 | Copy-trading bot — mirror top Hyperliquid traders |

<sub>🌐 [purffle.com](https://purffle.com) · 💼 by [Chaman Raj](https://github.com/Chamanrajragu) · ⭐ Star to support open-source</sub>

<sub>Keywords: copy trading bot, hyperliquid bot, crypto copy trading, on-chain trading, defi trading bot</sub>

---

## Need Something Like This Built for You?

I wrote this. I also write Python for other people — fixed price, agreed before I start.

- **Python automation** — batch file processing, Excel/CSV cleaning, API pulls, scheduled reports, packaged as a `.exe` if you do not use Python · *1–5 days*
- **Web scraping** — clean data as Excel, CSV, JSON or Sheets, plus the reusable scraper · *1–4 days*
- **Custom AI chatbots** — trained on your own docs, full source code, no monthly fee · *2–7 days*
- **Excel and Google Sheets** — formulas, dashboards, macros, Apps Script · *1–4 days*

I only take work I can verify myself before delivering it — I run it on your real data first.

[![Hire me on Fiverr](https://img.shields.io/badge/Hire_me_on_Fiverr-1DBF73?style=for-the-badge&logo=fiverr&logoColor=white)](https://www.fiverr.com/purffle)
[![Email](https://img.shields.io/badge/info@purffle.com-d97757?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:info@purffle.com)

More of what I have built: [purffle.com](https://purffle.com) · [purffle.tools](https://purffle.tools) · [purffleai.com](https://purffleai.com) · [purfflestudios.com](https://purfflestudios.com)


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
