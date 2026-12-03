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
| KR | 36.0 | $68.18 | $68.01 | $2,448.29 | $-6.30 | -0.3% |
| IESC | 10.0 | $168.97 | $203.67 | $2,036.70 | +$346.95 | +20.5% |
| REGN | 2.0 | $737.32 | $1,000.57 | $2,001.14 | +$526.50 | +35.7% |
| LNG | 6.0 | $309.90 | $324.23 | $1,945.38 | +$85.95 | +4.6% |
| LOW | 8.0 | $217.92 | $238.00 | $1,904.04 | +$160.64 | +9.2% |
| NOK | 230.0 | $8.13 | $8.24 | $1,896.35 | +$27.12 | +1.4% |
| PRVA | 60.0 | $25.71 | $26.78 | $1,606.80 | +$64.20 | +4.2% |
| CBRL | 20.0 | $75.34 | $72.43 | $1,448.60 | $-58.20 | -3.9% |
| ADSK | 6.0 | $250.77 | $237.17 | $1,423.02 | $-81.60 | -5.4% |
| CRWD | 5.0 | $204.95 | $271.64 | $1,358.20 | +$333.47 | +32.5% |
| MRK | 7.0 | $133.62 | $142.92 | $1,000.44 | +$65.10 | +7.0% |
| OKTA | 4.0 | $207.37 | $231.59 | $926.36 | +$96.88 | +11.7% |
| PANW | 2.0 | $344.05 | $462.10 | $924.20 | +$236.10 | +34.3% |
| BBIO | 10.0 | $87.39 | $90.52 | $905.20 | +$31.30 | +3.6% |
| ABBV | 3.0 | $273.24 | $285.36 | $856.08 | +$36.37 | +4.4% |
| SJM | 6.0 | $130.50 | $132.47 | $794.82 | +$11.79 | +1.5% |
| JNJ | 3.0 | $270.38 | $264.34 | $793.02 | $-18.13 | -2.2% |
| CRDO | 7.0 | $109.45 | $112.67 | $788.73 | +$22.54 | +2.9% |
| DIS | 6.0 | $121.16 | $129.77 | $778.62 | +$51.69 | +7.1% |
| ADI | 2.0 | $319.11 | $365.21 | $730.42 | +$92.20 | +14.4% |
| UNH | 2.0 | $332.69 | $363.16 | $726.32 | +$60.93 | +9.2% |
| HPE | 15.0 | $39.60 | $48.11 | $721.65 | +$127.65 | +21.5% |
| TEM | 9.0 | $52.23 | $64.27 | $578.43 | +$108.41 | +23.1% |
| SPCX | 4.0 | $127.27 | $138.84 | $555.36 | +$46.28 | +9.1% |
| HRL | 27.0 | $19.09 | $19.52 | $526.90 | +$11.52 | +2.2% |
| DXCM | 5.0 | $73.23 | $71.29 | $356.45 | $-9.69 | -2.6% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,815.85  
**Cash:** $4,784.30  
**Total P&L:** +$2,369.67 (+8.6%)  
**Positions:** 27  
*Last updated: 2026-12-03T20:57:33.566308+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| HRL | sell | 27 | - | stop | 2026-12-03 17:13 | new |
| DXCM | sell | 5 | - | stop | 2026-12-03 16:13 | new |
| CRWD | sell | 5 | - | stop | 2026-12-03 15:40 | new |
| TEM | sell | 9 | - | stop | 2026-12-03 15:20 | new |
| OKTA | sell | 4 | - | stop | 2026-12-03 15:20 | new |
| KR | sell | 36 | - | stop | 2026-12-03 15:15 | new |
| PANW | sell | 2 | - | stop | 2026-12-03 15:00 | new |
| UNH | sell | 2 | - | stop | 2026-12-03 14:45 | new |
| HPE | sell | 15 | - | stop | 2026-12-03 14:40 | new |
| CBRL | sell | 20 | - | stop | 2026-12-02 15:09 | new |
| CRDO | sell | 7 | - | stop | 2026-12-02 15:08 | new |
| LOW | sell | 8 | - | stop | 2026-12-02 15:05 | new |
| LNG | sell | 6 | - | stop | 2026-12-02 14:55 | new |
| MRK | sell | 7 | - | stop | 2026-12-02 14:45 | new |
| REGN | sell | 2 | - | stop | 2026-12-02 14:35 | new |
| IESC | sell | 10 | - | stop | 2026-12-01 20:35 | new |
| NOK | sell | 230 | - | stop | 2026-12-01 18:16 | new |
| DIS | sell | 6 | - | stop | 2026-12-01 17:05 | new |
| ADI | sell | 2 | - | stop | 2026-12-01 15:45 | new |
| SPCX | sell | 4 | - | stop | 2026-11-30 15:55 | new |
| PRVA | sell | 60 | - | stop | 2026-11-25 18:45 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ADSK | sell | 6 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |
| SJM | sell | 6 | - | stop | 2026-11-24 15:09 | new |
| JNJ | sell | 3 | - | stop | 2026-11-20 17:49 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$712.85 | 78 |
| 2 | @nivychu | 1 | 0% | $-64.40 | 78 |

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
