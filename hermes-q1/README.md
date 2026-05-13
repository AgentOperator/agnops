# Hermes Paper Q1 2026 — Dataset + Notebook

![cover](../assets/hermes-paper-q1.png)

> Every paper trade an autonomous prediction-market agent closed in Q1 2026. No curation. No survivorship bias. Raw output.

## What's in the dataset

- `trades.csv` — id, event, side (yes/no), size, edge, fair_yes_price, slippage_pct, gas_usd, pnl, closed_at, status
- `analysis.ipynb` — Jupyter notebook computing win rate, sharpe, max drawdown, alpha decay over time
- `results.md` — 1-page summary of what the data shows

## Honest disclaimers

- This is **paper trading**. Numbers are simulated execution against real Polymarket orderbooks via py-clob-client.
- Slippage model walks the orderbook depth (not a flat % approximation).
- Gas modeled at $0.05 per round-trip on Polygon.
- Sample size is small. Edge alpha decay confirmed empirically.

## Status

🚧 Sanitized dataset coming next push. Want a specific column or analysis? Open an issue.

---

*Part of [AgnOps](../README.md) · @AgnOps on X*
