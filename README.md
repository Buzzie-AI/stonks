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
| KR | 36.0 | $68.18 | $70.30 | $2,530.80 | +$76.22 | +3.1% |
| REGN | 2.0 | $737.32 | $1,018.84 | $2,037.68 | +$563.03 | +38.2% |
| LNG | 6.0 | $309.90 | $324.61 | $1,947.66 | +$88.23 | +4.8% |
| LOW | 8.0 | $217.92 | $239.53 | $1,916.24 | +$172.84 | +9.9% |
| NOK | 230.0 | $8.13 | $7.92 | $1,821.60 | $-47.63 | -2.5% |
| TPL | 6.0 | $277.77 | $279.70 | $1,678.20 | +$11.59 | +0.7% |
| PRVA | 60.0 | $25.71 | $26.73 | $1,603.80 | +$61.20 | +4.0% |
| CBRL | 20.0 | $75.34 | $75.03 | $1,500.60 | $-6.20 | -0.4% |
| ADSK | 6.0 | $250.77 | $241.85 | $1,451.10 | $-53.52 | -3.6% |
| EW | 13.0 | $107.07 | $107.67 | $1,399.71 | +$7.83 | +0.6% |
| CRWD | 5.0 | $204.95 | $267.31 | $1,336.55 | +$311.82 | +30.4% |
| VEEV | 4.0 | $270.68 | $274.73 | $1,098.92 | +$16.19 | +1.5% |
| MRK | 7.0 | $133.62 | $144.56 | $1,011.92 | +$76.58 | +8.2% |
| PANW | 2.0 | $344.05 | $466.61 | $933.22 | +$245.12 | +35.6% |
| OKTA | 4.0 | $207.37 | $228.41 | $913.64 | +$84.16 | +10.2% |
| AEE | 8.0 | $114.29 | $113.76 | $910.08 | $-4.27 | -0.5% |
| BBIO | 10.0 | $87.39 | $90.75 | $907.50 | +$33.60 | +3.8% |
| ABBV | 3.0 | $273.24 | $289.55 | $868.65 | +$48.94 | +6.0% |
| SJM | 6.0 | $130.50 | $136.16 | $816.96 | +$33.93 | +4.3% |
| JNJ | 3.0 | $270.38 | $268.29 | $804.87 | $-6.28 | -0.8% |
| DIS | 6.0 | $121.16 | $130.03 | $780.18 | +$53.25 | +7.3% |
| UNH | 2.0 | $332.69 | $362.16 | $724.32 | +$58.93 | +8.9% |
| ADI | 2.0 | $319.11 | $350.09 | $700.18 | +$61.96 | +9.7% |
| HPE | 15.0 | $39.60 | $46.22 | $693.30 | +$99.30 | +16.7% |
| HRL | 27.0 | $19.09 | $20.30 | $548.10 | +$32.71 | +6.3% |
| SPCX | 4.0 | $127.27 | $132.01 | $528.04 | +$18.96 | +3.7% |
| TEVA | 11.0 | $40.30 | $40.37 | $444.07 | +$0.82 | +0.2% |
| DXCM | 5.0 | $73.23 | $72.52 | $362.60 | $-3.54 | -1.0% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,740.74  
**Cash:** $2,470.25  
**Total P&L:** +$2,035.76 (+6.7%)  
**Positions:** 29  
*Last updated: 2026-12-06T02:13:39.193853+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| TEVA | sell | 11 | - | stop | 2026-12-04 17:49 | new |
| REGN | sell | 2 | - | stop | 2026-12-04 17:06 | new |
| HRL | sell | 27 | - | stop | 2026-12-04 15:25 | new |
| AEE | sell | 8 | - | stop | 2026-12-04 15:11 | new |
| SJM | sell | 6 | - | stop | 2026-12-04 15:10 | new |
| EW | sell | 13 | - | stop | 2026-12-04 15:09 | new |
| TPL | sell | 6 | - | stop | 2026-12-04 15:09 | new |
| VEEV | sell | 4 | - | stop | 2026-12-04 15:08 | new |
| KR | sell | 36 | - | stop | 2026-12-04 15:05 | new |
| DXCM | sell | 5 | - | stop | 2026-12-03 16:13 | new |
| CRWD | sell | 5 | - | stop | 2026-12-03 15:40 | new |
| OKTA | sell | 4 | - | stop | 2026-12-03 15:20 | new |
| PANW | sell | 2 | - | stop | 2026-12-03 15:00 | new |
| UNH | sell | 2 | - | stop | 2026-12-03 14:45 | new |
| HPE | sell | 15 | - | stop | 2026-12-03 14:40 | new |
| CBRL | sell | 20 | - | stop | 2026-12-02 15:09 | new |
| LOW | sell | 8 | - | stop | 2026-12-02 15:05 | new |
| LNG | sell | 6 | - | stop | 2026-12-02 14:55 | new |
| MRK | sell | 7 | - | stop | 2026-12-02 14:45 | new |
| NOK | sell | 230 | - | stop | 2026-12-01 18:16 | new |
| DIS | sell | 6 | - | stop | 2026-12-01 17:05 | new |
| ADI | sell | 2 | - | stop | 2026-12-01 15:45 | new |
| SPCX | sell | 4 | - | stop | 2026-11-30 15:55 | new |
| PRVA | sell | 60 | - | stop | 2026-11-25 18:45 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ADSK | sell | 6 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |
| JNJ | sell | 3 | - | stop | 2026-11-20 17:49 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$730.00 | 78 |
| 2 | @nivychu | 1 | 0% | $-95.11 | 78 |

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
