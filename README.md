# ☁️ Ichimoku Strategy Suite — Live Dashboard

A multi-strategy Ichimoku screener + portfolio backtester on Streamlit, yfinance,
and Streamlit's built-in charts (no plotly needed). Seven strategies, each with a
screener and a backtest tab, over a market-cap-filtered NYSE / NASDAQ / TSX
universe on 15m / 1h / 4h / 1d timeframes.

## Strategies
- **Chikou v2** — inside/below-cloud breakout (TK bullish & rising + clean Chikou breakout, ADX gate)
- **TK Cross** — TK gold cross below kumo → clean Chikou breakout, price > SMA50
- **Under Kumo** — cross + price under cloud + Chikou breakout + higher-timeframe cloud confirm
- **Kumo Break** — close crosses above cloud top, both lines rising; 10% SL / 30% TP / time stop; flips short on a reversal candle
- **🌊 Shomega** — 潮目 "the tide turns": TK gold cross below kumo (heads-up) → clean Chikou breakout above price 26 bars back, not over-extended
- **➰ Twin Line** — Tenkan (blue) > Kijun (red) and both sloping up, ADX gate
- **🎯 Break-Pull** — breakout above cloud + Chikou + SMA50 (arm) → pullback to Tenkan that holds above cloud → reclaim of pullback high (trigger). Fill next-bar open, stop = pullback low − buffer, Kijun-trail exit

Shared infra: $100K capital, $5K/position, 20 max concurrent positions,
next-open fills, no look-ahead. Report: total P&L, win rate, profit factor,
expectancy, max drawdown, equity curve, monthly P&L, per-trade CSV.

## Run locally
```bash
python3 -m pip install -r requirements.txt
python3 -m streamlit run ichimoku_dashboard.py
```

## Deploy on Streamlit Community Cloud

**IMPORTANT — `requirements.txt` must be at the REPO ROOT.** Streamlit Cloud does
not look inside subfolders for it. If your app file lives in a subfolder (e.g.
`best/ichimoku_dashboard.py`), the layout must be:

```
your-repo/                      ← repo root
├── requirements.txt            ← MUST be here, at the root
└── best/
    └── ichimoku_dashboard.py   ← your app (Main file path = best/ichimoku_dashboard.py)
```

Steps:
1. Put `requirements.txt` at the repo root and commit it (confirm it shows in the
   top-level file list on GitHub).
2. share.streamlit.io → **New app** → pick repo + branch.
3. **Main file path** = the full path to the app, including any subfolder
   (e.g. `best/ichimoku_dashboard.py`).
4. Deploy. If it was failing before, use **Manage app → ⋮ → Reboot app** to force
   a clean reinstall, or delete + redeploy.

### Why this version can't hit the old plotly error
plotly has been removed entirely — the charts now use Streamlit's built-in
`st.line_chart` / `st.bar_chart`. Even if `requirements.txt` fails to load, the
app only needs Streamlit (a Cloud default) plus **yfinance** for data. So the only
package that must install is yfinance.

Notes:
- `streamlit-autorefresh` is optional (lazy import); drop it freely.
- The Yahoo screener isn't in every yfinance build; the app falls back to a
  built-in ~200-name large-cap universe automatically.
- Every tab has an error boundary — a bad-data tab shows its traceback in an
  expander and the rest of the app keeps working.
