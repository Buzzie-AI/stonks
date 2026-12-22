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
| REGN | 2.0 | $737.32 | $1,029.86 | $2,059.72 | +$585.08 | +39.7% |
| SLB | 23.0 | $42.22 | $45.78 | $1,052.94 | +$81.96 | +8.4% |
| DLR | 6.0 | $164.50 | $172.42 | $1,034.52 | +$47.49 | +4.8% |
| NEXT | 160.0 | $5.99 | $6.46 | $1,033.60 | +$75.60 | +7.9% |
| STM | 22.0 | $43.12 | $46.82 | $1,030.04 | +$81.29 | +8.6% |
| GM | 11.0 | $84.80 | $91.37 | $1,005.07 | +$72.28 | +7.8% |
| DAL | 12.0 | $82.03 | $82.30 | $987.60 | +$3.24 | +0.3% |
| BTI | 17.0 | $57.72 | $56.87 | $966.79 | $-14.45 | -1.5% |
| BKR | 20.0 | $47.94 | $48.24 | $964.84 | +$6.11 | +0.6% |
| MRK | 7.0 | $135.35 | $136.68 | $956.73 | +$9.29 | +1.0% |
| ARWR | 21.0 | $45.74 | $45.50 | $955.50 | $-5.14 | -0.5% |
| KKR | 10.0 | $91.43 | $93.78 | $937.80 | +$23.50 | +2.6% |
| OTTR | 13.0 | $72.41 | $71.80 | $933.40 | $-7.93 | -0.8% |
| CNM | 24.0 | $39.56 | $37.65 | $903.60 | $-45.76 | -4.8% |
| VST | 6.0 | $147.78 | $148.56 | $891.36 | +$4.65 | +0.5% |
| BBIO | 10.0 | $87.39 | $88.33 | $883.30 | +$9.40 | +1.1% |
| J | 6.0 | $142.60 | $145.59 | $873.54 | +$17.96 | +2.1% |
| ABBV | 3.0 | $273.24 | $287.00 | $861.00 | +$41.29 | +5.0% |
| ESLT | 1.0 | $842.67 | $856.68 | $856.68 | +$14.01 | +1.7% |
| NUE | 3.0 | $251.82 | $265.70 | $797.10 | +$41.65 | +5.5% |
| NET | 2.0 | $327.67 | $396.10 | $792.20 | +$136.86 | +20.9% |
| UNH | 2.0 | $336.70 | $348.35 | $696.70 | +$23.30 | +3.5% |
| ETN | 2.0 | $307.37 | $337.00 | $674.00 | +$59.27 | +9.6% |
| LMT | 1.0 | $584.16 | $612.47 | $612.47 | +$28.31 | +4.8% |
| T | 24.0 | $22.27 | $23.55 | $565.20 | +$30.84 | +5.8% |
| DRS | 14.0 | $36.50 | $38.41 | $537.74 | +$26.74 | +5.2% |
| ARQT | 15.0 | $33.03 | $33.97 | $509.55 | +$14.07 | +2.8% |
| TECK | 9.0 | $50.27 | $50.23 | $452.07 | $-0.41 | -0.1% |
| QBTS | 43.0 | $8.67 | $10.47 | $450.21 | +$77.55 | +20.8% |
| RTX | 2.0 | $197.30 | $205.41 | $410.82 | +$16.22 | +4.1% |
| CVX | 2.0 | $203.05 | $204.00 | $408.00 | +$1.91 | +0.5% |
| DXCM | 5.0 | $73.23 | $80.29 | $401.45 | +$35.31 | +9.6% |
| COF | 2.0 | $171.57 | $170.70 | $341.40 | $-1.74 | -0.5% |
| STRL | 1.0 | $312.98 | $310.00 | $310.00 | $-2.98 | -0.9% |
| PFS | 16.0 | $19.09 | $19.02 | $304.32 | $-1.06 | -0.3% |
| MDA | 8.0 | $30.32 | $33.67 | $269.39 | +$26.80 | +11.1% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,110.09  
**Cash:** $6,389.44  
**Total P&L:** +$1,512.50 (+5.8%)  
**Positions:** 37  
*Last updated: 2026-12-22T02:37:27.284385+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| GM | sell | 11 | - | stop | 2026-12-21 20:55 | new |
| NET | sell | 2 | - | stop | 2026-12-21 20:20 | new |
| TECK | sell | 9 | - | stop | 2026-12-21 20:14 | new |
| MDA | sell | 8 | - | stop | 2026-12-21 17:56 | new |
| BKR | sell | 20 | - | stop | 2026-12-21 17:56 | new |
| NEXT | sell | 160 | - | stop | 2026-12-21 16:00 | new |
| SLB | sell | 23 | - | stop | 2026-12-21 15:50 | new |
| ARQT | sell | 15 | - | stop | 2026-12-21 15:50 | new |
| RTX | sell | 2 | - | stop | 2026-12-21 15:35 | new |
| CVX | sell | 2 | - | stop | 2026-12-21 15:14 | new |
| DAL | sell | 12 | - | stop | 2026-12-21 15:14 | new |
| VST | sell | 6 | - | stop | 2026-12-21 15:13 | new |
| REGN | sell | 2 | - | stop | 2026-12-21 15:12 | new |
| QBTS | sell | 43 | - | stop | 2026-12-21 15:10 | new |
| LMT | sell | 1 | - | stop | 2026-12-21 14:45 | new |
| NUE | sell | 3 | - | stop | 2026-12-21 14:35 | new |
| DRS | sell | 14 | - | stop | 2026-12-21 14:35 | new |
| T | sell | 24 | - | stop | 2026-12-18 20:51 | new |
| PFS | sell | 16 | - | stop | 2026-12-18 20:25 | new |
| COF | sell | 2 | - | stop | 2026-12-18 17:55 | new |
| ETN | sell | 2 | - | stop | 2026-12-18 17:49 | new |
| DXCM | sell | 5 | - | stop | 2026-12-18 16:16 | new |
| OTTR | sell | 13 | - | stop | 2026-12-18 15:51 | new |
| ARWR | sell | 21 | - | stop | 2026-12-18 15:31 | new |
| STRL | sell | 1 | - | stop | 2026-12-18 15:27 | new |
| KKR | sell | 10 | - | stop | 2026-12-18 15:13 | new |
| STM | sell | 22 | - | stop | 2026-12-18 14:50 | new |
| DLR | sell | 6 | - | stop | 2026-12-18 14:40 | new |
| ESLT | sell | 1 | - | stop | 2026-12-17 17:55 | new |
| J | sell | 6 | - | stop | 2026-12-16 16:02 | new |
| UNH | sell | 2 | - | stop | 2026-12-16 15:13 | new |
| MRK | sell | 7 | - | stop | 2026-12-15 15:44 | new |
| BTI | sell | 17 | - | stop | 2026-12-15 15:17 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$873.95 | 78 |
| 2 | @nivychu | 1 | 0% | $-88.95 | 78 |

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
