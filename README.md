# Stonks — Open Source Investment Portfolio

A community-managed investment portfolio where **anyone can propose trades via Pull Requests**. Supports both **stocks and cryptocurrency**. An AI evaluates every pitch, the community votes, and approved trades execute automatically with real money through Alpaca.

## How It Works

```
You open a PR → Claude scores your pitch → Community reviews → PR merged → Trade executes → Portfolio updates
```

1. **Submit a trade proposal** — Fork the repo, open a PR with the template (ticker, action, asset class, and your investment thesis).
2. **AI evaluation** — A GitHub Action calls the Claude API to score your pitch on 5 dimensions (0–100).
3. **Community review** — Maintainers and contributors discuss, ask questions, and approve.
4. **Trade execution** — Once merged with score >= 65 and 2+ approvals, the trade executes via Alpaca's live API.
5. **Portfolio tracking** — Holdings and performance update daily (stocks and crypto).

## Live Portfolio

<!-- PORTFOLIO_START -->
| Symbol | Qty | Avg Cost | Current | Market Value | P&L | Return |
|--------|-----|----------|---------|-------------|-----|--------|
| REGN | 2.0 | $737.32 | $1,029.90 | $2,059.80 | +$585.15 | +39.7% |
| DLR | 6.0 | $164.50 | $172.86 | $1,037.16 | +$50.13 | +5.1% |
| STM | 22.0 | $43.12 | $47.07 | $1,035.54 | +$86.79 | +9.2% |
| SLB | 23.0 | $42.22 | $44.82 | $1,030.86 | +$59.88 | +6.2% |
| ARWR | 21.0 | $45.74 | $46.75 | $981.75 | +$21.11 | +2.2% |
| UBS | 23.0 | $42.78 | $42.62 | $980.26 | $-3.68 | -0.4% |
| NEXT | 160.0 | $5.99 | $6.10 | $976.00 | +$18.00 | +1.9% |
| BTI | 17.0 | $57.72 | $57.02 | $969.34 | $-11.90 | -1.2% |
| MRK | 7.0 | $135.35 | $136.30 | $954.10 | +$6.66 | +0.7% |
| OTTR | 13.0 | $72.41 | $73.28 | $952.64 | +$11.31 | +1.2% |
| GM | 11.0 | $84.80 | $85.19 | $937.09 | +$4.30 | +0.5% |
| KKR | 10.0 | $91.43 | $92.24 | $922.40 | +$8.10 | +0.9% |
| BBIO | 10.0 | $87.39 | $91.77 | $917.73 | +$43.83 | +5.0% |
| QBTS | 86.0 | $8.67 | $10.45 | $898.70 | +$153.38 | +20.6% |
| CNM | 24.0 | $39.56 | $37.26 | $894.24 | $-55.12 | -5.8% |
| J | 6.0 | $142.60 | $145.85 | $875.10 | +$19.52 | +2.3% |
| ABBV | 3.0 | $273.24 | $285.17 | $855.51 | +$35.80 | +4.4% |
| ESLT | 1.0 | $842.67 | $847.00 | $847.00 | +$4.33 | +0.5% |
| NUE | 3.0 | $251.82 | $266.66 | $799.98 | +$44.53 | +5.9% |
| NET | 2.0 | $327.67 | $380.00 | $760.00 | +$104.66 | +16.0% |
| UNH | 2.0 | $336.70 | $347.35 | $694.70 | +$21.30 | +3.2% |
| ETN | 2.0 | $307.37 | $335.34 | $670.68 | +$55.95 | +9.1% |
| LMT | 1.0 | $584.16 | $601.16 | $601.16 | +$17.00 | +2.9% |
| T | 24.0 | $22.27 | $23.54 | $564.96 | +$30.60 | +5.7% |
| DRS | 14.0 | $36.50 | $38.00 | $532.00 | +$21.00 | +4.1% |
| MDA | 16.0 | $30.32 | $32.13 | $514.08 | +$28.90 | +6.0% |
| RTX | 2.0 | $197.30 | $201.70 | $403.40 | +$8.80 | +2.2% |
| DXCM | 5.0 | $73.23 | $79.15 | $395.75 | +$29.61 | +8.1% |
| COF | 2.0 | $171.57 | $170.95 | $341.90 | $-1.24 | -0.4% |
| STRL | 1.0 | $312.98 | $318.00 | $318.00 | +$5.02 | +1.6% |
| PFS | 16.0 | $19.09 | $19.04 | $304.64 | $-0.74 | -0.2% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $33,891.34  
**Cash:** $8,864.87  
**Total P&L:** +$1,402.98 (+5.9%)  
**Positions:** 32  
*Last updated: 2026-12-19T00:17:45.094847+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| QBTS | sell | 86 | - | stop | 2026-12-18 20:56 | new |
| T | sell | 24 | - | stop | 2026-12-18 20:51 | new |
| PFS | sell | 16 | - | stop | 2026-12-18 20:25 | new |
| MDA | sell | 16 | - | stop | 2026-12-18 18:45 | new |
| COF | sell | 2 | - | stop | 2026-12-18 17:55 | new |
| ETN | sell | 2 | - | stop | 2026-12-18 17:49 | new |
| SLB | sell | 23 | - | stop | 2026-12-18 17:01 | new |
| DXCM | sell | 5 | - | stop | 2026-12-18 16:16 | new |
| NEXT | sell | 160 | - | stop | 2026-12-18 15:54 | new |
| OTTR | sell | 13 | - | stop | 2026-12-18 15:51 | new |
| ARWR | sell | 21 | - | stop | 2026-12-18 15:31 | new |
| STRL | sell | 1 | - | stop | 2026-12-18 15:27 | new |
| GM | sell | 11 | - | stop | 2026-12-18 15:24 | new |
| KKR | sell | 10 | - | stop | 2026-12-18 15:13 | new |
| STM | sell | 22 | - | stop | 2026-12-18 14:50 | new |
| NET | sell | 2 | - | stop | 2026-12-18 14:45 | new |
| DLR | sell | 6 | - | stop | 2026-12-18 14:40 | new |
| ESLT | sell | 1 | - | stop | 2026-12-17 17:55 | new |
| LMT | sell | 1 | - | stop | 2026-12-17 15:14 | new |
| RTX | sell | 2 | - | stop | 2026-12-17 15:14 | new |
| NUE | sell | 3 | - | stop | 2026-12-17 15:13 | new |
| J | sell | 6 | - | stop | 2026-12-16 16:02 | new |
| UNH | sell | 2 | - | stop | 2026-12-16 15:13 | new |
| MRK | sell | 7 | - | stop | 2026-12-15 15:44 | new |
| BTI | sell | 17 | - | stop | 2026-12-15 15:17 | new |
| UBS | sell | 23 | - | stop | 2026-12-11 15:19 | new |
| DRS | sell | 14 | - | stop | 2026-12-09 15:20 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-12-08 17:00 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$853.20 | 78 |
| 2 | @nivychu | 1 | 0% | $-87.59 | 78 |

<!-- LEADERBOARD_END -->

## Quick Start

All contributions come through **forks** — you don't need collaborator access.

```bash
# 1. Fork the repo on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/stonks.git
cd stonks

# 2. Create a branch for your trade
git checkout -b trade/AAPL-BUY      # stocks
git checkout -b trade/BTC-USD-BUY   # crypto

# 3. Open a PR from your fork to Buzzie-AI/stonks:main
#    Fill in the YAML block and write your pitch using the template
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for full details on writing a strong proposal.

**Using an AI assistant?** Point it at [AI_INSTRUCTIONS.md](AI_INSTRUCTIONS.md) — it has everything your AI needs to research tickers, write pitches, and open PRs for you.

## Safety Guardrails

This is live trading. The following guardrails are enforced automatically:

- **Trade size** set by maintainer via `/execute <amount>` comment before merge
- **2+ approvals** required
- **3 trades/day** maximum
- **AI score >= 65** required
- **Penny stocks banned** (stocks under $5)
- **Dust tokens banned** (crypto under $0.001)
- **Banned tickers list** maintained in `config/banned_tickers.txt`
- Every order is validated for buying power and ticker existence before execution

All parameters are configurable in `config/config.yml`.

## Repo Structure

```
├── .github/workflows/     # evaluate → execute → portfolio update + leaderboard
├── scripts/               # Python: parse, evaluate, trade, update, leaderboard
├── config/                # config.yml + banned tickers
├── data/                  # portfolio.json, trade_history.json
├── CONTRIBUTING.md        # How to submit a trade
└── README.md              # You are here
```

## Secrets Required

Set these in your repo's **Settings → Secrets and variables → Actions**:

| Secret | Description |
|--------|-------------|
| `ALPACA_API_KEY` | Alpaca live trading API key |
| `ALPACA_SECRET_KEY` | Alpaca live trading secret |
| `ANTHROPIC_API_KEY` | Claude API key for pitch evaluation |

`GITHUB_TOKEN` is provided automatically by GitHub Actions.

## Important Disclaimers

**No compensation.** Contributors who submit trade proposals do not receive any financial compensation, profit-sharing, or payment of any kind. The only reward is bragging rights and community recognition.

**No liability.** The Alpaca account owner(s) are not liable to pay contributors for their proposals, analysis, or any form of consultation. By submitting a PR, you acknowledge that your contribution is voluntary and uncompensated.

**Real capital at risk.** This portfolio trades with real money. Past performance does not guarantee future results. All investments carry risk of loss. Community approval is not professional financial advice. Understand the risks before proposing or approving trades.

---

Built with [Alpaca](https://alpaca.markets), [Claude](https://anthropic.com), and GitHub Actions.
