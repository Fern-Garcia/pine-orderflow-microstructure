# Pine Script v6 Orderflow Microstructure Suite

Production **Pine Script v6** indicator and companion backtesting strategy delivering institutional-grade volume profile analysis, `CVD` exhaustion, liquidity sweep detection, gamma/dealer hedging regime estimation, and a compact mobile-friendly HUD — engineered to stay well under TradingView Free Tier compute limits (`< 80 ms`).

---

## Files
- [`src/Orderflow_Sniper_Pro_Indicator_v6.pine`](src/Orderflow_Sniper_Pro_Indicator_v6.pine) — Overlay indicator with auto-detected walk-forward presets, dynamic right-side Volume Profile, `HVN` zones, diagonal imbalances, absorption bubbles, `Gamma Flip` / `Call Wall` / `Put Wall` levels, immediate opposite-direction reversals, JSON webhook alerts, and an 8-row mobile HUD.
- [`src/Orderflow_Sniper_Pro_Strategy_v6.pine`](src/Orderflow_Sniper_Pro_Strategy_v6.pine) — Strategy Tester mirror with `50%` TP1 partial + automatic Break-Even trailing, TP2 runner, `36`-bar time stop, and direct opposite-direction reversal (`Stop & Reverse`).

---

## Compute Optimization Engineering (Free Tier Safe)

Heavy multi-level orderflow indicators routinely hit TradingView's execution-time cap. This implementation avoids timeouts via four structural optimizations:

1. **Zero `request.security_lower_tf` Calls:** Replaces expensive `1m` intrabar array loops across thousands of bars with an `O(1)` analytical buy/sell decomposition combining close-location value and upper/lower wick rejection.
2. **At Most 1 Lightweight `request.security` Call:** Only fetches volume proxies (`NASDAQ:QQQ` for `NDX` cash, `AMEX:SPY` for `SPX` cash) when the chart symbol has zero native volume.
3. **Bar-Indexed Volume Profile Caching:** Computes the `24`-bin rolling profile (`[1 .. vpLb]`) only inside the last `inCalcBars` bars (`750` default) and caches results per `bar_index`, eliminating redundant per-tick recalculation on the live candle.
4. **Strict Top-Level `simple int` Series Calls:** All `ta.*` and `math.sum` operations run at top-level outside conditional branches.

---

## Signal Engine & Smart HUD

- **Auto-Detected Asset Presets:** `XAUUSD`, `NAS100` (`US100`, `USTEC`, `NDX`, `NQ1!`), `QQQ`, `SPY`, `SPX` (`US500`, `SPX500`), `NVDA`, and `GLD`.
- **Three Early-Entry Triggers:**
  - `[Abs]` / `[CVD]`: Aggressive volume absorption or cumulative delta exhaustion on an `HVN`/Imbalance shelf with clear room before the opposing wall.
  - `[Sweep]`: Liquidity stop-sweep beyond the prior 4-bar high/low reclaiming inside the range.
  - `[PB]`: Compact continuation pullback (`<= 1.25 × ATR14`) in `GAMMA-` or strong directional client flow (`>= 55%`).
- **Direction-Aware Cooldown:** Suppresses redundant same-side triggers for `4` bars while allowing **immediate `1`-bar opposite-direction reversals** when market structure flips.
- **Zero Ghost Signals:** Active trades track `TP1 -> [BE]`, `TP2`, `SL`, and expiration (`inSigValidBars`), clearing stale lines and switching the HUD to `EN ESPERA (...)`.

---

## Installation
1. Open a `5m` chart in TradingView (`QQQ`, `SPY`, `US100`, `XAUUSD`, `NVDA`, `GLD`).
2. Open **Pine Editor**, paste [`src/Orderflow_Sniper_Pro_Indicator_v6.pine`](src/Orderflow_Sniper_Pro_Indicator_v6.pine), and click **Add to chart**.
3. Optionally load [`src/Orderflow_Sniper_Pro_Strategy_v6.pine`](src/Orderflow_Sniper_Pro_Strategy_v6.pine) to inspect equity curves in the **Strategy Tester**.

---

## License
Licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE)** (`Copyright (c) 2026 Fernando Garcia`). Free for personal, educational, and technical evaluation use; commercial use, monetization, or resale is strictly prohibited without prior written permission.

For commercial licensing, custom integration, or consulting inquiries, contact **Fernando Garcia** via GitHub: [@Fern-Garcia](https://github.com/Fern-Garcia) (open an issue in this repository).

---

## Disclaimer & Limitation of Liability
- **Not Financial Advice:** All software, indicators, backtests, and documentation in this repository are provided strictly for **quantitative research, educational, and technical portfolio evaluation purposes only**. Nothing herein constitutes financial, investment, legal, or trading advice, nor a recommendation or solicitation to buy or sell any financial instrument.
- **Trading Risk & Zero Liability:** Trading equities, ETFs, futures, options, forex, and leveraged CFDs carries a high level of risk and may result in the loss of all invested capital. Past or simulated walk-forward/out-of-sample performance is not indicative of future results. The software is provided **"AS IS"**, without warranty of any kind regarding data accuracy, latency, uptime, or fitness for live execution. Under no circumstances shall **Fernando Garcia (`@Fern-Garcia`)** be held liable or responsible for any direct, indirect, incidental, or consequential financial losses or damages arising from the use, misuse, or interpretation of this code.
- **Third-Party Trademarks & Data Compliance:** *TradingView®*, *Pine Script®*, *MetaTrader 5®*, *Cloudflare®*, *Telegram®*, *Alpaca®*, and *OANDA®* are trademarks of their respective owners; this project is independent and not affiliated with or endorsed by any of them. Users are solely responsible for complying with the terms of service and market-data licensing rules of any third-party API or platform they connect.
