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
| REGN | 2.0 | $737.32 | $1,010.22 | $2,020.44 | +$545.79 | +37.0% |
| LLY | 1.0 | $1,417.95 | $1,349.02 | $1,349.02 | $-68.93 | -4.9% |
| NET | 3.0 | $327.67 | $353.25 | $1,059.75 | +$76.74 | +7.8% |
| DLR | 6.0 | $164.50 | $164.79 | $988.74 | +$1.71 | +0.2% |
| RKLB | 17.0 | $56.67 | $57.41 | $975.97 | +$12.54 | +1.3% |
| BTI | 17.0 | $57.72 | $57.05 | $969.85 | $-11.39 | -1.2% |
| SLB | 23.0 | $42.22 | $42.04 | $966.92 | $-4.06 | -0.4% |
| MRK | 7.0 | $135.35 | $136.07 | $952.49 | +$5.05 | +0.5% |
| UBS | 23.0 | $42.78 | $41.24 | $948.52 | $-35.42 | -3.6% |
| RCL | 3.0 | $324.26 | $311.37 | $934.11 | $-38.67 | -4.0% |
| BBIO | 10.0 | $87.39 | $91.08 | $910.80 | +$36.90 | +4.2% |
| CNM | 24.0 | $39.56 | $37.84 | $908.16 | $-41.20 | -4.3% |
| ABBV | 3.0 | $273.24 | $280.20 | $840.60 | +$20.89 | +2.5% |
| LDOS | 6.0 | $143.52 | $134.86 | $809.16 | $-51.96 | -6.0% |
| DIS | 6.0 | $121.16 | $128.35 | $770.10 | +$43.17 | +5.9% |
| T | 24.0 | $22.27 | $22.32 | $535.68 | +$1.32 | +0.2% |
| DRS | 14.0 | $36.50 | $36.20 | $506.80 | $-4.20 | -0.8% |
| DXCM | 5.0 | $73.23 | $76.76 | $383.80 | +$17.66 | +4.8% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $33,243.55  
**Cash:** $16,412.64  
**Total P&L:** +$505.95 (+3.1%)  
**Positions:** 19  
*Last updated: 2026-12-16T09:28:36.933814+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| MRK | sell | 7 | - | stop | 2026-12-15 15:44 | new |
| SLB | sell | 23 | - | stop | 2026-12-15 15:25 | new |
| BTI | sell | 17 | - | stop | 2026-12-15 15:17 | new |
| NET | sell | 3 | - | stop | 2026-12-15 15:06 | new |
| DLR | sell | 6 | - | stop | 2026-12-14 15:31 | new |
| RCL | sell | 3 | - | stop | 2026-12-14 15:22 | new |
| RKLB | sell | 17 | - | stop | 2026-12-14 15:16 | new |
| UBS | sell | 23 | - | stop | 2026-12-11 15:19 | new |
| DRS | sell | 14 | - | stop | 2026-12-09 15:20 | new |
| LDOS | sell | 6 | - | stop | 2026-12-09 15:13 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-12-08 17:00 | new |
| DXCM | sell | 5 | - | stop | 2026-12-08 15:35 | new |
| T | sell | 24 | - | stop | 2026-12-08 15:05 | new |
| LLY | sell | 1 | - | stop | 2026-12-07 15:11 | new |
| DIS | sell | 6 | - | stop | 2026-12-01 17:05 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$741.30 | 78 |
| 2 | @nivychu | 1 | 0% | $-94.94 | 78 |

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
