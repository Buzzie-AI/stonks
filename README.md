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
| KR | 36.0 | $68.18 | $70.02 | $2,520.72 | +$66.14 | +2.7% |
| REGN | 2.0 | $737.32 | $1,039.00 | $2,078.00 | +$603.36 | +40.9% |
| LNG | 6.0 | $309.90 | $323.00 | $1,938.00 | +$78.57 | +4.2% |
| TDS | 55.0 | $35.75 | $34.67 | $1,906.85 | $-59.54 | -3.0% |
| LOW | 8.0 | $217.92 | $233.35 | $1,866.80 | +$123.40 | +7.1% |
| NOK | 230.0 | $8.13 | $7.88 | $1,812.40 | $-56.83 | -3.0% |
| TPL | 6.0 | $277.77 | $273.29 | $1,639.74 | $-26.87 | -1.6% |
| PRVA | 60.0 | $25.71 | $25.85 | $1,551.00 | +$8.40 | +0.6% |
| CBRL | 20.0 | $75.34 | $73.70 | $1,474.00 | $-32.80 | -2.2% |
| ADSK | 6.0 | $250.77 | $237.82 | $1,426.92 | $-77.70 | -5.2% |
| LLY | 1.0 | $1,417.95 | $1,425.93 | $1,425.93 | +$7.98 | +0.6% |
| EW | 13.0 | $107.07 | $107.88 | $1,402.44 | +$10.56 | +0.8% |
| VEEV | 4.0 | $270.68 | $282.00 | $1,128.00 | +$45.27 | +4.2% |
| MRK | 7.0 | $133.62 | $142.98 | $1,000.86 | +$65.52 | +7.0% |
| PANW | 2.0 | $344.05 | $463.08 | $926.16 | +$238.06 | +34.6% |
| BBIO | 10.0 | $87.39 | $90.97 | $909.71 | +$35.81 | +4.1% |
| AEE | 8.0 | $114.29 | $113.31 | $906.48 | $-7.87 | -0.9% |
| ABBV | 3.0 | $273.24 | $288.01 | $864.03 | +$44.32 | +5.4% |
| SJM | 6.0 | $130.50 | $137.94 | $827.63 | +$44.60 | +5.7% |
| JNJ | 3.0 | $270.38 | $267.60 | $802.80 | $-8.35 | -1.0% |
| DIS | 6.0 | $121.16 | $132.60 | $795.60 | +$68.67 | +9.4% |
| UNH | 2.0 | $332.69 | $358.28 | $716.56 | +$51.17 | +7.7% |
| BE | 3.0 | $196.84 | $203.83 | $611.49 | +$20.97 | +3.5% |
| OKLO | 28.0 | $18.63 | $19.01 | $532.28 | +$10.69 | +2.0% |
| TEVA | 11.0 | $40.30 | $39.07 | $429.77 | $-13.48 | -3.0% |
| DXCM | 5.0 | $73.23 | $76.35 | $381.75 | +$15.61 | +4.3% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,415.36  
**Cash:** $2,539.44  
**Total P&L:** +$1,255.65 (+4.1%)  
**Positions:** 27  
*Last updated: 2026-12-08T07:02:57.910605+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| OKLO | sell | 28 | - | stop | 2026-12-07 15:18 | new |
| TDS | sell | 55 | - | stop | 2026-12-07 15:16 | new |
| BE | sell | 3 | - | stop | 2026-12-07 15:11 | new |
| LLY | sell | 1 | - | stop | 2026-12-07 15:11 | new |
| TEVA | sell | 11 | - | stop | 2026-12-04 17:49 | new |
| REGN | sell | 2 | - | stop | 2026-12-04 17:06 | new |
| AEE | sell | 8 | - | stop | 2026-12-04 15:11 | new |
| SJM | sell | 6 | - | stop | 2026-12-04 15:10 | new |
| EW | sell | 13 | - | stop | 2026-12-04 15:09 | new |
| TPL | sell | 6 | - | stop | 2026-12-04 15:09 | new |
| VEEV | sell | 4 | - | stop | 2026-12-04 15:08 | new |
| KR | sell | 36 | - | stop | 2026-12-04 15:05 | new |
| DXCM | sell | 5 | - | stop | 2026-12-03 16:13 | new |
| PANW | sell | 2 | - | stop | 2026-12-03 15:00 | new |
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
| 1 | @sudharshan-nn | 1 | 100% | +$733.85 | 78 |
| 2 | @nivychu | 1 | 0% | $-81.56 | 78 |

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
