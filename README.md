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
| REGN | 2.0 | $737.32 | $1,028.36 | $2,056.71 | +$582.07 | +39.5% |
| SLB | 23.0 | $42.22 | $46.16 | $1,061.68 | +$90.70 | +9.3% |
| NEXT | 160.0 | $5.99 | $6.57 | $1,051.20 | +$93.20 | +9.7% |
| DLR | 6.0 | $164.50 | $171.11 | $1,026.66 | +$39.63 | +4.0% |
| STM | 22.0 | $43.12 | $45.31 | $996.82 | +$48.07 | +5.1% |
| DAL | 12.0 | $82.03 | $82.29 | $987.48 | +$3.12 | +0.3% |
| GM | 11.0 | $84.80 | $89.50 | $984.50 | +$51.71 | +5.5% |
| BTI | 17.0 | $57.72 | $57.46 | $976.82 | $-4.42 | -0.5% |
| BKR | 20.0 | $47.94 | $47.68 | $953.60 | $-5.13 | -0.5% |
| MRK | 7.0 | $135.35 | $136.19 | $953.33 | +$5.89 | +0.6% |
| OTTR | 13.0 | $72.41 | $71.91 | $934.83 | $-6.50 | -0.7% |
| KKR | 10.0 | $91.43 | $92.60 | $926.00 | +$11.70 | +1.3% |
| ARWR | 21.0 | $45.74 | $43.68 | $917.28 | $-43.37 | -4.5% |
| CNM | 24.0 | $39.56 | $37.33 | $895.92 | $-53.44 | -5.6% |
| VST | 6.0 | $147.78 | $148.76 | $892.55 | +$5.84 | +0.7% |
| J | 6.0 | $142.60 | $145.25 | $871.50 | +$15.92 | +1.9% |
| ABBV | 3.0 | $273.24 | $288.17 | $864.51 | +$44.80 | +5.5% |
| ESLT | 1.0 | $842.67 | $847.32 | $847.32 | +$4.65 | +0.6% |
| NUE | 3.0 | $251.82 | $269.43 | $808.29 | +$52.84 | +7.0% |
| NET | 2.0 | $327.67 | $389.77 | $779.54 | +$124.20 | +18.9% |
| UNH | 2.0 | $336.70 | $344.25 | $688.50 | +$15.11 | +2.2% |
| LMT | 1.0 | $584.16 | $614.74 | $614.74 | +$30.58 | +5.2% |
| T | 24.0 | $22.27 | $23.92 | $574.08 | +$39.72 | +7.4% |
| DRS | 14.0 | $36.50 | $37.57 | $525.98 | +$14.98 | +2.9% |
| ARQT | 15.0 | $33.03 | $33.80 | $507.00 | +$11.52 | +2.3% |
| TAK | 23.0 | $21.59 | $21.47 | $493.81 | $-2.88 | -0.6% |
| BLCO | 25.0 | $19.54 | $19.51 | $487.75 | $-0.87 | -0.2% |
| MRVL | 3.0 | $158.53 | $162.00 | $486.00 | +$10.41 | +2.2% |
| GILD | 3.0 | $161.87 | $161.55 | $484.65 | $-0.96 | -0.2% |
| SNY | 9.0 | $53.15 | $53.25 | $479.25 | +$0.94 | +0.2% |
| AMD | 1.0 | $467.12 | $477.94 | $477.94 | +$10.82 | +2.3% |
| TECK | 9.0 | $50.27 | $47.26 | $425.34 | $-27.14 | -6.0% |
| SNPS | 1.0 | $425.40 | $424.00 | $424.00 | $-1.40 | -0.3% |
| CVX | 2.0 | $203.05 | $208.00 | $416.00 | +$9.91 | +2.4% |
| KLAC | 3.0 | $137.88 | $138.51 | $415.53 | +$1.89 | +0.5% |
| RTX | 2.0 | $197.30 | $206.00 | $412.00 | +$17.40 | +4.4% |
| NVDA | 3.0 | $135.00 | $135.34 | $406.02 | +$1.03 | +0.3% |
| DXCM | 5.0 | $73.23 | $78.80 | $394.00 | +$27.86 | +7.6% |
| LRCX | 2.0 | $176.61 | $180.79 | $361.58 | +$8.36 | +2.4% |
| COF | 2.0 | $171.57 | $169.88 | $339.76 | $-3.38 | -1.0% |
| PFS | 16.0 | $19.09 | $19.08 | $305.28 | $-0.10 | -0.0% |
| MDA | 8.0 | $30.32 | $32.59 | $260.72 | +$18.13 | +7.5% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $33,927.88  
**Cash:** $4,161.40  
**Total P&L:** +$1,243.42 (+4.4%)  
**Positions:** 43  
*Last updated: 2026-12-23T01:14:02.442966+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| BLCO | sell | 25 | - | stop | 2026-12-22 20:26 | new |
| NVDA | sell | 3 | - | stop | 2026-12-22 20:25 | new |
| KLAC | sell | 3 | - | stop | 2026-12-22 20:16 | new |
| SNY | sell | 9 | - | stop | 2026-12-22 20:04 | new |
| SNPS | sell | 1 | - | stop | 2026-12-22 19:15 | new |
| TAK | sell | 23 | - | stop | 2026-12-22 19:04 | new |
| GILD | sell | 3 | - | stop | 2026-12-22 17:55 | new |
| LRCX | sell | 2 | - | stop | 2026-12-22 17:54 | new |
| AMD | sell | 1 | - | stop | 2026-12-22 17:54 | new |
| MRVL | sell | 3 | - | stop | 2026-12-22 17:53 | new |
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
| LMT | sell | 1 | - | stop | 2026-12-21 14:45 | new |
| NUE | sell | 3 | - | stop | 2026-12-21 14:35 | new |
| DRS | sell | 14 | - | stop | 2026-12-21 14:35 | new |
| T | sell | 24 | - | stop | 2026-12-18 20:51 | new |
| PFS | sell | 16 | - | stop | 2026-12-18 20:25 | new |
| COF | sell | 2 | - | stop | 2026-12-18 17:55 | new |
| DXCM | sell | 5 | - | stop | 2026-12-18 16:16 | new |
| OTTR | sell | 13 | - | stop | 2026-12-18 15:51 | new |
| ARWR | sell | 21 | - | stop | 2026-12-18 15:31 | new |
| KKR | sell | 10 | - | stop | 2026-12-18 15:13 | new |
| STM | sell | 22 | - | stop | 2026-12-18 14:50 | new |
| DLR | sell | 6 | - | stop | 2026-12-18 14:40 | new |
| ESLT | sell | 1 | - | stop | 2026-12-17 17:55 | new |
| J | sell | 6 | - | stop | 2026-12-16 16:02 | new |
| UNH | sell | 2 | - | stop | 2026-12-16 15:13 | new |
| MRK | sell | 7 | - | stop | 2026-12-15 15:44 | new |
| BTI | sell | 17 | - | stop | 2026-12-15 15:17 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$857.60 | 78 |
| 2 | @nivychu | 1 | 0% | $-82.05 | 78 |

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
