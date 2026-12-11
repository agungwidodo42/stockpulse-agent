# StockPulse Agent

A rules-based research agent for tokenized stocks on Base. Set a goal, risk tolerance, and horizon; the agent ranks eight tokenized-stock candidates, explains the trade-offs in plain English, and proposes a capped allocation you can test in a $1,000 paper portfolio simulator.

Built for **Base Stocks Maxxing** (Agentic Stock Finance track), 11 December 2026.

## What it does

- **Watchlist** — eight tokenized-stock themes (AAPL, NVDA, MSFT, AMZN, META, TSLA, GOOGL, COIN) with momentum and risk scores, search, filter, and sort.
- **Rules-based agent** — a transparent scoring model (not an LLM) that blends momentum and risk based on your goal, risk tolerance, and horizon, shows a fit table for every candidate, explains trade-offs, and proposes a capped allocation.
- **Paper simulator** — apply the agent's plan in one click, adjust allocation sliders, and watch diversification, risk, and momentum meters update. Shareable strategy card included.
- **Live Base reads** — latest Base mainnet block and gas price via public RPC, with graceful fallback.
- **Read-only wallet** — connect a wallet to see its Base ETH balance, switch to Base, and open Basescan. No signatures, no deposits, no trade execution.

## Honest scope

- Market prices are a **clearly labeled synthetic demo dataset**, not live prices.
- No tokenized-stock contracts are integrated onchain yet; the tickers are research themes.
- Informational only. Not financial advice. Does not enable trading for US users.

## Run it

Single static file, no build step:

```bash
open index.html
```

or serve the folder with any static host (GitHub Pages, Vercel, Netlify).

## How the agent scores

- Momentum: `clamp(50 + 4*trend + 2*change, 2, 98)`
- Risk: `clamp(volatility * 26, 5, 97)`
- Fit: a goal/risk/horizon-weighted blend of momentum and inverse risk, clamped to 15–90% momentum weight.
- Allocation: proportional to fit among selected candidates, with a single-name cap; the trade-off text only claims a cap when it actually binds.

## Roadmap

1. Licensed live tokenized-stock market data.
2. Real issuer/contract integrations on Base.
3. Builder Code attribution for onchain activity.
4. Saved watchlists and shareable plan URLs.
