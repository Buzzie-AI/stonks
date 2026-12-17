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
| REGN | 2.0 | $737.32 | $1,023.00 | $2,046.00 | +$571.36 | +38.8% |
| NET | 3.0 | $327.67 | $352.00 | $1,056.00 | +$72.99 | +7.4% |
| DLR | 6.0 | $164.50 | $167.77 | $1,006.62 | +$19.59 | +2.0% |
| STM | 22.0 | $43.12 | $43.99 | $967.78 | +$19.03 | +2.0% |
| SLB | 23.0 | $42.22 | $41.90 | $963.70 | $-7.28 | -0.8% |
| BTI | 17.0 | $57.72 | $56.56 | $961.52 | $-19.72 | -2.0% |
| UBS | 23.0 | $42.78 | $41.70 | $959.10 | $-24.84 | -2.5% |
| ETN | 3.0 | $307.37 | $316.91 | $950.74 | +$28.65 | +3.1% |
| MRK | 7.0 | $135.35 | $134.27 | $939.89 | $-7.55 | -0.8% |
| RCL | 3.0 | $324.26 | $306.17 | $918.51 | $-54.27 | -5.6% |
| BBIO | 10.0 | $87.39 | $91.24 | $912.40 | +$38.50 | +4.4% |
| CNM | 24.0 | $39.56 | $37.39 | $897.36 | $-52.00 | -5.5% |
| J | 6.0 | $142.60 | $142.22 | $853.32 | $-2.26 | -0.3% |
| ABBV | 3.0 | $273.24 | $283.83 | $851.49 | +$31.78 | +3.9% |
| QBTS | 86.0 | $8.67 | $8.80 | $756.80 | +$11.48 | +1.5% |
| UNH | 2.0 | $336.70 | $339.75 | $679.50 | +$6.11 | +0.9% |
| T | 24.0 | $22.27 | $22.38 | $537.12 | +$2.76 | +0.5% |
| DRS | 14.0 | $36.50 | $35.32 | $494.48 | $-16.52 | -3.2% |
| DXCM | 5.0 | $73.23 | $77.19 | $385.95 | +$19.81 | +5.4% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $33,125.46  
**Cash:** $15,987.18  
**Total P&L:** +$637.61 (+3.9%)  
**Positions:** 20  
*Last updated: 2026-12-17T01:45:07.679956+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| J | sell | 6 | - | stop | 2026-12-16 16:02 | new |
| QBTS | sell | 86 | - | stop | 2026-12-16 15:36 | new |
| ETN | sell | 3 | - | stop | 2026-12-16 15:21 | new |
| STM | sell | 22 | - | stop | 2026-12-16 15:14 | new |
| UNH | sell | 2 | - | stop | 2026-12-16 15:13 | new |
| NET | sell | 3 | - | stop | 2026-12-16 14:35 | new |
| MRK | sell | 7 | - | stop | 2026-12-15 15:44 | new |
| SLB | sell | 23 | - | stop | 2026-12-15 15:25 | new |
| BTI | sell | 17 | - | stop | 2026-12-15 15:17 | new |
| DLR | sell | 6 | - | stop | 2026-12-14 15:31 | new |
| RCL | sell | 3 | - | stop | 2026-12-14 15:22 | new |
| UBS | sell | 23 | - | stop | 2026-12-11 15:19 | new |
| DRS | sell | 14 | - | stop | 2026-12-09 15:20 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-12-08 17:00 | new |
| DXCM | sell | 5 | - | stop | 2026-12-08 15:35 | new |
| T | sell | 24 | - | stop | 2026-12-08 15:05 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$760.40 | 78 |
| 2 | @nivychu | 1 | 0% | $-89.74 | 78 |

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
