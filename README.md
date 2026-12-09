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
| KR | 36.0 | $68.18 | $69.50 | $2,502.00 | +$47.42 | +1.9% |
| REGN | 2.0 | $737.32 | $1,061.40 | $2,122.79 | +$648.15 | +44.0% |
| LNG | 6.0 | $309.90 | $326.00 | $1,956.00 | +$96.57 | +5.2% |
| TDS | 55.0 | $35.75 | $34.64 | $1,905.20 | $-61.19 | -3.1% |
| LOW | 8.0 | $217.92 | $230.36 | $1,842.88 | +$99.48 | +5.7% |
| NOK | 230.0 | $8.13 | $7.74 | $1,780.20 | $-89.03 | -4.8% |
| TPL | 6.0 | $277.77 | $268.13 | $1,608.78 | $-57.83 | -3.5% |
| PRVA | 60.0 | $25.71 | $26.40 | $1,584.00 | +$41.40 | +2.7% |
| ADSK | 6.0 | $250.77 | $240.94 | $1,445.64 | $-58.98 | -3.9% |
| CBRL | 20.0 | $75.34 | $72.12 | $1,442.40 | $-64.40 | -4.3% |
| LLY | 1.0 | $1,417.95 | $1,423.84 | $1,423.84 | +$5.89 | +0.4% |
| EW | 13.0 | $107.07 | $107.05 | $1,391.65 | $-0.23 | -0.0% |
| VEEV | 4.0 | $270.68 | $277.00 | $1,108.00 | +$25.27 | +2.3% |
| MRK | 7.0 | $133.62 | $143.70 | $1,005.90 | +$70.56 | +7.5% |
| CNM | 24.0 | $39.56 | $40.01 | $960.24 | +$10.88 | +1.1% |
| PANW | 2.0 | $344.05 | $463.42 | $926.84 | +$238.74 | +34.7% |
| BBIO | 10.0 | $87.39 | $88.62 | $886.20 | +$12.30 | +1.4% |
| ABBV | 3.0 | $273.24 | $290.89 | $872.67 | +$52.96 | +6.5% |
| SJM | 6.0 | $130.50 | $135.36 | $812.16 | +$29.13 | +3.7% |
| JNJ | 3.0 | $270.38 | $268.09 | $804.27 | $-6.88 | -0.8% |
| DIS | 6.0 | $121.16 | $132.93 | $797.58 | +$70.65 | +9.7% |
| UNH | 2.0 | $332.69 | $359.12 | $718.24 | +$52.85 | +7.9% |
| T | 24.0 | $22.27 | $22.90 | $549.60 | +$15.24 | +2.9% |
| OKLO | 28.0 | $18.63 | $18.65 | $522.20 | +$0.61 | +0.1% |
| LEU | 6.0 | $74.48 | $75.51 | $453.06 | +$6.20 | +1.4% |
| TEVA | 11.0 | $40.30 | $39.32 | $432.52 | $-10.73 | -2.4% |
| DXCM | 5.0 | $73.23 | $78.05 | $390.25 | +$24.11 | +6.6% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,302.61  
**Cash:** $2,057.50  
**Total P&L:** +$1,199.13 (+3.9%)  
**Positions:** 28  
*Last updated: 2026-12-09T05:31:44.536084+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| LEU | sell | 6 | - | stop | 2026-12-08 18:00 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-12-08 17:00 | new |
| DXCM | sell | 5 | - | stop | 2026-12-08 15:35 | new |
| T | sell | 24 | - | stop | 2026-12-08 15:05 | new |
| PANW | sell | 2 | - | stop | 2026-12-08 14:51 | new |
| VEEV | sell | 4 | - | stop | 2026-12-08 14:41 | new |
| OKLO | sell | 28 | - | stop | 2026-12-07 15:18 | new |
| TDS | sell | 55 | - | stop | 2026-12-07 15:16 | new |
| LLY | sell | 1 | - | stop | 2026-12-07 15:11 | new |
| TEVA | sell | 11 | - | stop | 2026-12-04 17:49 | new |
| SJM | sell | 6 | - | stop | 2026-12-04 15:10 | new |
| EW | sell | 13 | - | stop | 2026-12-04 15:09 | new |
| TPL | sell | 6 | - | stop | 2026-12-04 15:09 | new |
| KR | sell | 36 | - | stop | 2026-12-04 15:05 | new |
| UNH | sell | 2 | - | stop | 2026-12-03 14:45 | new |
| CBRL | sell | 20 | - | stop | 2026-12-02 15:09 | new |
| LOW | sell | 8 | - | stop | 2026-12-02 15:05 | new |
| LNG | sell | 6 | - | stop | 2026-12-02 14:55 | new |
| MRK | sell | 7 | - | stop | 2026-12-02 14:45 | new |
| NOK | sell | 230 | - | stop | 2026-12-01 18:16 | new |
| DIS | sell | 6 | - | stop | 2026-12-01 17:05 | new |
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
| 1 | @sudharshan-nn | 1 | 100% | +$769.20 | 78 |
| 2 | @nivychu | 1 | 0% | $-81.36 | 78 |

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
