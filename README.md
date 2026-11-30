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
| WMT | 15.0 | $125.31 | $132.73 | $1,990.95 | +$111.37 | +5.9% |
| REGN | 2.0 | $737.32 | $994.04 | $1,988.08 | +$513.43 | +34.8% |
| LOW | 8.0 | $217.92 | $236.46 | $1,891.68 | +$148.28 | +8.5% |
| IESC | 10.0 | $168.97 | $181.90 | $1,819.00 | +$129.25 | +7.7% |
| PRVA | 60.0 | $25.71 | $25.97 | $1,558.20 | +$15.60 | +1.0% |
| ADSK | 6.0 | $250.77 | $250.74 | $1,504.44 | $-0.18 | -0.0% |
| PANW | 3.0 | $344.05 | $372.18 | $1,116.54 | +$84.39 | +8.2% |
| CRWD | 5.0 | $204.95 | $219.80 | $1,099.00 | +$74.27 | +7.2% |
| NBIS | 12.0 | $77.92 | $91.03 | $1,092.36 | +$157.32 | +16.8% |
| MRK | 7.0 | $133.62 | $142.00 | $994.00 | +$58.66 | +6.3% |
| BBIO | 10.0 | $87.39 | $90.51 | $905.11 | +$31.21 | +3.6% |
| ABBV | 3.0 | $273.24 | $292.74 | $878.22 | +$58.51 | +7.1% |
| JNJ | 3.0 | $270.38 | $275.00 | $825.00 | +$13.85 | +1.7% |
| DIS | 6.0 | $121.16 | $127.57 | $765.42 | +$38.49 | +5.3% |
| SJM | 6.0 | $130.50 | $126.86 | $761.16 | $-21.87 | -2.8% |
| ADI | 2.0 | $319.11 | $352.00 | $704.00 | +$65.78 | +10.3% |
| UNH | 2.0 | $332.69 | $351.90 | $703.80 | +$38.41 | +5.8% |
| MDT | 7.0 | $99.19 | $95.41 | $667.87 | $-26.46 | -3.8% |
| HPE | 15.0 | $39.60 | $42.90 | $643.50 | +$49.50 | +8.3% |
| TEM | 11.0 | $52.23 | $56.76 | $624.36 | +$49.88 | +8.7% |
| SPCX | 4.0 | $127.27 | $133.10 | $532.40 | +$23.32 | +4.6% |
| TU | 46.0 | $9.60 | $10.69 | $491.52 | +$49.93 | +11.3% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $30,679.72  
**Cash:** $7,123.11  
**Total P&L:** +$1,662.95 (+7.6%)  
**Positions:** 23  
*Last updated: 2026-11-30T02:36:33.634360+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| SPCX | sell | 4 | - | stop | 2026-11-25 20:21 | new |
| NBIS | sell | 12 | - | stop | 2026-11-25 19:05 | new |
| PRVA | sell | 60 | - | stop | 2026-11-25 18:45 | new |
| IESC | sell | 10 | - | stop | 2026-11-25 18:45 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ADSK | sell | 6 | - | stop | 2026-11-25 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-11-25 17:56 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |
| TU | sell | 46 | - | stop | 2026-11-25 17:10 | new |
| LOW | sell | 8 | - | stop | 2026-11-25 17:05 | new |
| TEM | sell | 11 | - | stop | 2026-11-25 15:08 | new |
| HPE | sell | 15 | - | stop | 2026-11-24 20:22 | new |
| WMT | sell | 15 | - | stop | 2026-11-24 17:42 | new |
| MRK | sell | 7 | - | stop | 2026-11-24 17:42 | new |
| MDT | sell | 7 | - | stop | 2026-11-24 15:09 | new |
| SJM | sell | 6 | - | stop | 2026-11-24 15:09 | new |
| ADI | sell | 2 | - | stop | 2026-11-24 15:09 | new |
| CRWD | sell | 5 | - | stop | 2026-11-23 15:12 | new |
| PANW | sell | 3 | - | stop | 2026-11-20 20:23 | new |
| JNJ | sell | 3 | - | stop | 2026-11-20 17:49 | new |
| UNH | sell | 2 | - | stop | 2026-11-19 18:14 | new |
| DIS | sell | 6 | - | stop | 2026-11-17 15:07 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$655.20 | 78 |
| 2 | @nivychu | 1 | 0% | $-37.42 | 78 |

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
