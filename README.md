> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# SIGNAL DESK · Gold/Forex Intelligent Signal Assistant

> A **human-in-the-loop trading assistant** that runs locally and never modifies or places orders: a multi-timeframe signal dashboard + an automated EA mining factory + AI three-stage review + a shadow ledger for post-trade review. Every candlestick calculation consumes **closed bars only**. Signals are for reference only and are not investment advice.

![Overview](docs/screenshots/overview.png)

## ✨ What It Is

SIGNAL DESK is built for the workflow where "a human places orders in MT5, and the system only supplies information." Its core principles are **read-only, never place orders, never predict, never fabricate**:

| Module | Function |
|---|---|
| **00 Overview** | The control radar: market temperature, the three key numbers (entry / stop / target), the risk-gate matrix, and global alerts pinned to the top |
| **01 EA Factory** | Fully automated strategy mining: parameter sweep → initial screen → deep validation (WFA + out-of-sample) → graded pool admission → one-click MQL5 EA generation |
| **02 Smart Assist** | An 8-panel candlestick information dashboard: multi-timeframe confluence, key levels, indicators, patterns, a four-condition traffic-light matrix, and a charted trade plan |
| **03 Run Monitor** | Link health, EA heartbeat, spreads, and alert auditing |
| **04 AI Trading** | AI three-stage review (direction review → risk review → position settlement) + a shadow ledger: real samples that are recorded but not settled, used to verify signal quality |

![Smart Assist](docs/screenshots/assist.png)

## 🔑 Design Highlights

- **Closed bars only**: every indicator, pattern, and signal calculation is based on bars already closed at `t + timeframe ≤ now` — no intra-bar jitter, no repainting, no future functions
- **Four-condition gate**: trend alignment / key price level / indicator pattern / reward-to-risk ≥ 2.5. Only when all four pass is a signal deemed "qualified," and the alert goes out three ways: on-page traffic light + browser chime + WeChat push
- **EA dry-run delivery chain**: generate `.mq5` → compile in MetaEditor → deploy to MT5 → attach, always with `InpDryRun=true`, so it reports its own results and never places an order; the EA carries its own visual panel in the top-left corner
- **Shadow ledger**: qualified signals are booked automatically and settled against subsequent price action using real spreads and slippage, accumulating R-value samples to verify signal expectancy. The gold primary ledger and the forex secondary ledger are physically isolated
- **Tiered notifications**: four notification types — price alerts / qualified signals / AI work orders / shadow settlements — with anti-flood cooldowns, quiet hours at night, and a daily cap
- **Data trustworthiness**: bridge files are read-only (`READ ONLY`), and the system is physically isolated from the order-placing interface

![EA Factory](docs/screenshots/ea-factory.png)

## 🏗 Architecture

```mermaid
flowchart LR
    MT5[MT5 terminal] -- Common\\Files CSV bridge (read-only) --> BRIDGE[gold/bridge.py data bridge]
    BRIDGE --> SERVE[signal_desk/serve.py single-process service]
    SERVE --> UI[Web UI 127.0.0.1:8777]
    SERVE --> MINER[miner.py EA mining]
    MINER --> POOL[(ea_pool.json candidate pool)]
    POOL --> MQ5[mq5.py / mq5_mined.py templates → MQL5]
    SERVE --> AI[ai_council.py AI three-stage review]
    AI --> SHADOW[shadow.py shadow ledger]
    SERVE --> NOTIFY[notify.py WeChat/Telegram push]
```

![AI Trading](docs/screenshots/ai-trading.png)

## 🚀 Quick Start

> Windows + MetaTrader 5 only (the data bridge relies on MT5's Common\Files).

```bash
# 1. Clone
git clone https://github.com/dsq8260/signal-desk.git
cd signal-desk

# 2. Create a virtual environment (Python 3.10+)
python -m venv .venv
.venv\Scripts\pip install numpy pandas requests

# 3. Copy the example configs into the runtime directory and adjust as needed
mkdir signal_desk\data
copy config-examples\*.json signal_desk\data\

# 4. Launch (or just double-click signal_desk\启动信号台.bat)
.venv\Scripts\python signal_desk\serve.py
```

Then open `http://127.0.0.1:8777/` in your browser. The first launch scans the MT5 bridge files automatically; if it reports the link as offline, check that MT5 is running and that the bridge EA is attached.

**Push configuration**: on the 04 page, open the "Mobile Push" collapsible card, choose a channel (PushPlus / WeCom / Telegram / Bark, etc.), enter the token, save, and send a test message.

## 📁 Directory Structure

```
signal_desk/     Service and UI (serve.py entry point, index.html + theme.css single-screen interface)
gold/            Data bridge, MT5 communication, strategy mining and backtesting library
src/validation/  Performance metrics (annualized Sharpe, drawdown tables)
mql5/            GoldBridge.mq5 bridge EA source
config-examples/ Example configs (sanitized)
docs/            Screenshots and documentation
tests/           Unit tests
```

## 🔒 Security and Privacy

- The repository contains no keys, account data, or runtime state (`.llm_key.json`, `signal_desk/data/`, and market-data CSVs are all excluded)
- Every EA the system generates is forced to `InpDryRun=true`; the delivery chain re-checks that switch and rejects anything that isn't a dry run
- All config files are generated automatically on first run, or copied from `config-examples/`

## 🤝 Contributing

You're welcome to help make this system better! The recommended flow:

1. **Suggest an idea / report a bug**: just open an [Issue](https://github.com/dsq8260/signal-desk/issues) describing the symptom, the reproduction steps, and the expected behavior — a screenshot helps a lot
2. **Change code**: fork the repo → create a branch → commit your changes → open a [Pull Request](https://github.com/dsq8260/signal-desk/pulls) explaining what you changed and why
3. **Ground rules**:
   - Keep the core red lines intact: read-only with no order placement, closed bars only, and EAs forced to `InpDryRun=true`
   - Don't introduce any keys or account data into the repository
   - For UI changes, please include before/after screenshots

This project is open source under the [MIT License](LICENSE) and is free to use, modify, and redistribute.

## ⚠️ Disclaimer

This project is a **personal research and information-assistance tool**: it is not investment advice, it promises no returns, and it takes no part in placing any orders. Signals are computed from historical data, and past performance does not indicate future results. Leveraged forex and precious-metals trading carries extremely high risk — please assess it yourself and take full responsibility for your own profit and loss.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
