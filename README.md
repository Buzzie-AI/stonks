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
| IESC | 10.0 | $168.97 | $204.66 | $2,046.60 | +$356.85 | +21.1% |
| REGN | 2.0 | $737.32 | $1,004.77 | $2,009.54 | +$534.89 | +36.3% |
| LNG | 6.0 | $309.90 | $327.08 | $1,962.51 | +$103.08 | +5.5% |
| WMT | 15.0 | $125.31 | $128.09 | $1,921.42 | +$41.85 | +2.2% |
| LOW | 8.0 | $217.92 | $237.55 | $1,900.40 | +$157.00 | +9.0% |
| NOK | 230.0 | $8.13 | $7.92 | $1,820.45 | $-48.78 | -2.6% |
| PRVA | 60.0 | $25.71 | $26.03 | $1,561.80 | +$19.20 | +1.2% |
| ADSK | 6.0 | $250.77 | $253.69 | $1,522.14 | +$17.52 | +1.2% |
| CBRL | 20.0 | $75.34 | $74.59 | $1,491.80 | $-15.00 | -1.0% |
| CRWD | 5.0 | $204.95 | $228.26 | $1,141.30 | +$116.57 | +11.4% |
| MRK | 7.0 | $133.62 | $145.26 | $1,016.82 | +$81.48 | +8.7% |
| BBIO | 10.0 | $87.39 | $88.93 | $889.30 | +$15.40 | +1.8% |
| ABBV | 3.0 | $273.24 | $288.68 | $866.04 | +$46.33 | +5.7% |
| OKTA | 4.0 | $207.37 | $208.00 | $832.00 | +$2.52 | +0.3% |
| JNJ | 3.0 | $270.38 | $270.35 | $811.05 | $-0.10 | -0.0% |
| PANW | 2.0 | $344.05 | $394.39 | $788.79 | +$100.69 | +14.6% |
| SJM | 6.0 | $130.50 | $131.46 | $788.76 | +$5.73 | +0.7% |
| DIS | 6.0 | $121.16 | $130.25 | $781.53 | +$54.60 | +7.5% |
| CRDO | 7.0 | $109.45 | $109.45 | $766.18 | +$0.00 | +0.0% |
| ADI | 2.0 | $319.11 | $359.99 | $719.98 | +$81.76 | +12.8% |
| UNH | 2.0 | $332.69 | $357.98 | $715.95 | +$50.56 | +7.6% |
| HPE | 15.0 | $39.60 | $45.81 | $687.23 | +$93.22 | +15.7% |
| YPF | 18.0 | $33.15 | $34.36 | $618.48 | +$21.80 | +3.6% |
| TEM | 9.0 | $52.23 | $62.58 | $563.22 | +$93.19 | +19.8% |
| SPCX | 4.0 | $127.27 | $137.86 | $551.44 | +$42.36 | +8.3% |
| TU | 46.0 | $9.60 | $10.55 | $485.53 | +$43.94 | +9.9% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $31,434.32  
**Cash:** $2,174.05  
**Total P&L:** +$2,016.67 (+7.4%)  
**Positions:** 27  
*Last updated: 2026-12-02T16:41:57.276072+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| UNH | sell | 2 | - | stop | 2026-12-02 15:45 | new |
| CBRL | sell | 20 | - | stop | 2026-12-02 15:09 | new |
| OKTA | sell | 4 | - | stop | 2026-12-02 15:08 | new |
| CRDO | sell | 7 | - | stop | 2026-12-02 15:08 | new |
| LOW | sell | 8 | - | stop | 2026-12-02 15:05 | new |
| LNG | sell | 6 | - | stop | 2026-12-02 14:55 | new |
| MRK | sell | 7 | - | stop | 2026-12-02 14:45 | new |
| REGN | sell | 2 | - | stop | 2026-12-02 14:35 | new |
| IESC | sell | 10 | - | stop | 2026-12-01 20:35 | new |
| NOK | sell | 230 | - | stop | 2026-12-01 18:16 | new |
| DIS | sell | 6 | - | stop | 2026-12-01 17:05 | new |
| YPF | sell | 18 | - | stop | 2026-12-01 16:56 | new |
| TEM | sell | 9 | - | stop | 2026-12-01 15:50 | new |
| PANW | sell | 2 | - | stop | 2026-12-01 15:48 | new |
| HPE | sell | 15 | - | stop | 2026-12-01 15:45 | new |
| ADI | sell | 2 | - | stop | 2026-12-01 15:45 | new |
| SPCX | sell | 4 | - | stop | 2026-11-30 15:55 | new |
| CRWD | sell | 5 | - | stop | 2026-11-30 15:40 | new |
| PRVA | sell | 60 | - | stop | 2026-11-25 18:45 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ADSK | sell | 6 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |
| TU | sell | 46 | - | stop | 2026-11-25 17:10 | new |
| WMT | sell | 15 | - | stop | 2026-11-24 17:42 | new |
| SJM | sell | 6 | - | stop | 2026-11-24 15:09 | new |
| JNJ | sell | 3 | - | stop | 2026-11-20 17:49 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$689.55 | 78 |
| 2 | @nivychu | 1 | 0% | $-39.52 | 78 |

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
