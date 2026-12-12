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
| REGN | 2.0 | $737.32 | $1,041.10 | $2,082.20 | +$607.55 | +41.2% |
| EW | 13.0 | $107.07 | $105.83 | $1,375.79 | $-16.09 | -1.2% |
| LLY | 1.0 | $1,417.95 | $1,374.86 | $1,374.86 | $-43.09 | -3.0% |
| UBS | 23.0 | $42.78 | $42.93 | $987.39 | +$3.45 | +0.3% |
| CNM | 24.0 | $39.56 | $38.80 | $931.20 | $-18.16 | -1.9% |
| BBIO | 10.0 | $87.39 | $89.86 | $898.60 | +$24.70 | +2.8% |
| ABBV | 3.0 | $273.24 | $290.78 | $872.34 | +$52.63 | +6.4% |
| LDOS | 6.0 | $143.52 | $141.58 | $849.48 | $-11.64 | -1.4% |
| DIS | 6.0 | $121.16 | $131.70 | $790.20 | +$63.27 | +8.7% |
| T | 24.0 | $22.27 | $22.53 | $540.72 | +$6.36 | +1.2% |
| DRS | 14.0 | $36.50 | $36.74 | $514.36 | +$3.36 | +0.7% |
| DXCM | 5.0 | $73.23 | $77.64 | $388.20 | +$22.06 | +6.0% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $33,478.43  
**Cash:** $21,873.09  
**Total P&L:** +$694.41 (+6.4%)  
**Positions:** 13  
*Last updated: 2026-12-12T10:57:23.187509+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| UBS | sell | 23 | - | stop | 2026-12-11 15:19 | new |
| DRS | sell | 14 | - | stop | 2026-12-09 15:20 | new |
| LDOS | sell | 6 | - | stop | 2026-12-09 15:13 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-12-08 17:00 | new |
| DXCM | sell | 5 | - | stop | 2026-12-08 15:35 | new |
| T | sell | 24 | - | stop | 2026-12-08 15:05 | new |
| LLY | sell | 1 | - | stop | 2026-12-07 15:11 | new |
| EW | sell | 13 | - | stop | 2026-12-04 15:09 | new |
| DIS | sell | 6 | - | stop | 2026-12-01 17:05 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$694.80 | 78 |
| 2 | @nivychu | 1 | 0% | $-81.03 | 78 |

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
