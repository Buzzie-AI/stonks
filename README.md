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
| REGN | 2.0 | $737.32 | $1,052.01 | $2,104.02 | +$629.38 | +42.7% |
| TDS | 55.0 | $35.75 | $34.66 | $1,906.30 | $-60.09 | -3.1% |
| LNG | 6.0 | $309.90 | $316.34 | $1,898.05 | +$38.62 | +2.1% |
| LOW | 8.0 | $217.92 | $236.62 | $1,892.97 | +$149.58 | +8.6% |
| NOK | 230.0 | $8.13 | $7.89 | $1,814.70 | $-54.53 | -2.9% |
| TPL | 6.0 | $277.77 | $274.65 | $1,647.90 | $-18.71 | -1.1% |
| ADSK | 6.0 | $250.77 | $237.50 | $1,425.00 | $-79.62 | -5.3% |
| LLY | 1.0 | $1,417.95 | $1,404.03 | $1,404.03 | $-13.92 | -1.0% |
| EW | 13.0 | $107.07 | $106.31 | $1,382.03 | $-9.85 | -0.7% |
| VEEV | 4.0 | $270.68 | $276.22 | $1,104.88 | +$22.15 | +2.0% |
| MRK | 7.0 | $133.62 | $141.47 | $990.29 | +$54.95 | +5.9% |
| CNM | 24.0 | $39.56 | $39.98 | $959.52 | +$10.16 | +1.1% |
| YOU | 17.0 | $55.27 | $55.39 | $941.63 | +$2.07 | +0.2% |
| BBIO | 10.0 | $87.39 | $89.86 | $898.60 | +$24.70 | +2.8% |
| ABBV | 3.0 | $273.24 | $291.76 | $875.28 | +$55.57 | +6.8% |
| LDOS | 6.0 | $143.52 | $141.45 | $848.70 | $-12.42 | -1.4% |
| DIS | 6.0 | $121.16 | $132.43 | $794.58 | +$67.65 | +9.3% |
| FNV | 3.0 | $268.00 | $264.02 | $792.06 | $-11.94 | -1.5% |
| UNH | 2.0 | $332.69 | $357.50 | $715.00 | +$49.61 | +7.5% |
| OKLO | 28.0 | $18.63 | $19.20 | $537.60 | +$16.01 | +3.1% |
| T | 24.0 | $22.27 | $22.37 | $536.88 | +$2.52 | +0.5% |
| DRS | 14.0 | $36.50 | $35.94 | $503.16 | $-7.84 | -1.5% |
| TEVA | 11.0 | $40.30 | $38.25 | $420.75 | $-22.50 | -5.1% |
| DXCM | 5.0 | $73.23 | $77.01 | $385.05 | +$18.91 | +5.2% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,082.03  
**Cash:** $7,303.05  
**Total P&L:** +$850.45 (+3.3%)  
**Positions:** 25  
*Last updated: 2026-12-10T09:23:04.570963+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| DRS | sell | 14 | - | stop | 2026-12-09 15:20 | new |
| YOU | sell | 17 | - | stop | 2026-12-09 15:15 | new |
| LDOS | sell | 6 | - | stop | 2026-12-09 15:13 | new |
| FNV | sell | 3 | - | stop | 2026-12-09 15:04 | new |
| OKLO | sell | 28 | - | stop | 2026-12-09 14:35 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-12-08 17:00 | new |
| DXCM | sell | 5 | - | stop | 2026-12-08 15:35 | new |
| T | sell | 24 | - | stop | 2026-12-08 15:05 | new |
| VEEV | sell | 4 | - | stop | 2026-12-08 14:41 | new |
| TDS | sell | 55 | - | stop | 2026-12-07 15:16 | new |
| LLY | sell | 1 | - | stop | 2026-12-07 15:11 | new |
| TEVA | sell | 11 | - | stop | 2026-12-04 17:49 | new |
| EW | sell | 13 | - | stop | 2026-12-04 15:09 | new |
| TPL | sell | 6 | - | stop | 2026-12-04 15:09 | new |
| UNH | sell | 2 | - | stop | 2026-12-03 14:45 | new |
| LOW | sell | 8 | - | stop | 2026-12-02 15:05 | new |
| LNG | sell | 6 | - | stop | 2026-12-02 14:55 | new |
| MRK | sell | 7 | - | stop | 2026-12-02 14:45 | new |
| NOK | sell | 230 | - | stop | 2026-12-01 18:16 | new |
| DIS | sell | 6 | - | stop | 2026-12-01 17:05 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ADSK | sell | 6 | - | stop | 2026-11-25 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$746.45 | 78 |
| 2 | @nivychu | 1 | 0% | $-80.80 | 78 |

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
