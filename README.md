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
| REGN | 2.0 | $737.32 | $1,046.33 | $2,092.66 | +$618.01 | +41.9% |
| SLB | 23.0 | $42.22 | $46.38 | $1,066.74 | +$95.76 | +9.9% |
| DLR | 6.0 | $164.50 | $173.76 | $1,042.56 | +$55.53 | +5.6% |
| DAL | 12.0 | $82.03 | $83.68 | $1,004.11 | +$19.75 | +2.0% |
| GM | 11.0 | $84.80 | $90.79 | $998.69 | +$65.90 | +7.1% |
| STM | 22.0 | $43.12 | $45.08 | $991.76 | +$43.01 | +4.5% |
| BTI | 17.0 | $57.72 | $58.22 | $989.74 | +$8.50 | +0.9% |
| MRK | 7.0 | $135.35 | $138.01 | $966.07 | +$18.63 | +2.0% |
| BKR | 20.0 | $47.94 | $48.30 | $966.00 | +$7.27 | +0.8% |
| OTTR | 13.0 | $72.41 | $72.90 | $947.70 | +$6.37 | +0.7% |
| KKR | 10.0 | $91.43 | $93.00 | $930.00 | +$15.70 | +1.7% |
| CNM | 24.0 | $39.56 | $38.40 | $921.60 | $-27.76 | -2.9% |
| VST | 6.0 | $147.78 | $148.03 | $888.18 | +$1.47 | +0.2% |
| J | 6.0 | $142.60 | $146.11 | $876.66 | +$21.08 | +2.5% |
| ABBV | 3.0 | $273.24 | $291.00 | $873.00 | +$53.29 | +6.5% |
| ESLT | 1.0 | $842.67 | $844.39 | $844.39 | +$1.72 | +0.2% |
| NET | 2.0 | $327.67 | $393.81 | $787.62 | +$132.28 | +20.2% |
| UNH | 2.0 | $336.70 | $347.00 | $694.00 | +$20.61 | +3.1% |
| LMT | 1.0 | $584.16 | $620.56 | $620.56 | +$36.40 | +6.2% |
| T | 24.0 | $22.27 | $24.21 | $581.04 | +$46.68 | +8.7% |
| NUE | 2.0 | $251.82 | $274.08 | $548.16 | +$44.53 | +8.8% |
| DRS | 14.0 | $36.50 | $38.10 | $533.40 | +$22.40 | +4.4% |
| NEXT | 80.0 | $5.99 | $6.54 | $522.98 | +$43.98 | +9.2% |
| NVTS | 72.0 | $6.90 | $7.02 | $505.44 | +$8.83 | +1.8% |
| ARQT | 15.0 | $33.03 | $33.64 | $504.60 | +$9.12 | +1.8% |
| TAK | 23.0 | $21.59 | $21.62 | $497.26 | +$0.57 | +0.1% |
| HLN | 53.0 | $9.39 | $9.36 | $496.08 | $-1.85 | -0.4% |
| BLCO | 25.0 | $19.54 | $19.70 | $492.50 | +$3.88 | +0.8% |
| ONDS | 105.0 | $4.72 | $4.69 | $492.45 | $-2.81 | -0.6% |
| VG | 43.0 | $11.46 | $11.42 | $491.06 | $-1.50 | -0.3% |
| MRVL | 3.0 | $158.53 | $162.78 | $488.34 | +$12.75 | +2.7% |
| VTRS | 25.0 | $19.79 | $19.52 | $488.00 | $-6.75 | -1.4% |
| GILD | 3.0 | $161.87 | $161.91 | $485.73 | +$0.12 | +0.0% |
| BA | 3.0 | $161.56 | $161.60 | $484.80 | +$0.11 | +0.0% |
| SNY | 9.0 | $53.15 | $53.82 | $484.36 | +$6.05 | +1.3% |
| AMD | 1.0 | $467.12 | $484.25 | $484.25 | +$17.13 | +3.7% |
| MAS | 6.0 | $76.93 | $77.17 | $463.02 | +$1.44 | +0.3% |
| TECK | 9.0 | $50.27 | $48.67 | $438.03 | $-14.45 | -3.2% |
| SNPS | 1.0 | $425.40 | $424.39 | $424.39 | $-1.01 | -0.2% |
| KLAC | 3.0 | $137.88 | $140.60 | $421.80 | +$8.16 | +2.0% |
| NVDA | 3.0 | $135.00 | $139.85 | $419.55 | +$14.56 | +3.6% |
| RTX | 2.0 | $197.30 | $209.39 | $418.78 | +$24.18 | +6.1% |
| CVX | 2.0 | $203.05 | $208.60 | $417.20 | +$11.11 | +2.7% |
| DXCM | 5.0 | $73.23 | $80.44 | $402.20 | +$36.06 | +9.8% |
| TSLA | 1.0 | $388.58 | $393.68 | $393.68 | +$5.10 | +1.3% |
| LRCX | 2.0 | $176.61 | $181.11 | $362.22 | +$9.00 | +2.5% |
| COF | 2.0 | $171.57 | $170.83 | $341.66 | $-1.48 | -0.4% |
| PFS | 16.0 | $19.09 | $19.17 | $306.72 | +$1.34 | +0.4% |
| MDA | 8.0 | $30.32 | $32.80 | $262.40 | +$19.81 | +8.2% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,211.77  
**Cash:** $2,057.63  
**Total P&L:** +$1,510.56 (+4.9%)  
**Positions:** 50  
*Last updated: 2026-12-24T01:19:43.643709+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| RTX | sell | 2 | - | stop | 2026-12-23 20:41 | new |
| MAS | sell | 6 | - | stop | 2026-12-23 17:52 | new |
| BA | sell | 3 | - | stop | 2026-12-23 17:52 | new |
| TSLA | sell | 1 | - | stop | 2026-12-23 15:36 | new |
| NVTS | sell | 72 | - | stop | 2026-12-23 15:30 | new |
| ONDS | sell | 105 | - | stop | 2026-12-23 15:17 | new |
| HLN | sell | 53 | - | stop | 2026-12-23 15:11 | new |
| VG | sell | 43 | - | stop | 2026-12-23 15:11 | new |
| VTRS | sell | 25 | - | stop | 2026-12-23 15:10 | new |
| NUE | sell | 2 | - | stop | 2026-12-23 15:08 | new |
| NEXT | sell | 80 | - | stop | 2026-12-23 15:08 | new |
| T | sell | 24 | - | stop | 2026-12-23 14:56 | new |
| LMT | sell | 1 | - | stop | 2026-12-23 14:41 | new |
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
| SLB | sell | 23 | - | stop | 2026-12-21 15:50 | new |
| ARQT | sell | 15 | - | stop | 2026-12-21 15:50 | new |
| CVX | sell | 2 | - | stop | 2026-12-21 15:14 | new |
| DAL | sell | 12 | - | stop | 2026-12-21 15:14 | new |
| VST | sell | 6 | - | stop | 2026-12-21 15:13 | new |
| REGN | sell | 2 | - | stop | 2026-12-21 15:12 | new |
| DRS | sell | 14 | - | stop | 2026-12-21 14:35 | new |
| PFS | sell | 16 | - | stop | 2026-12-18 20:25 | new |
| COF | sell | 2 | - | stop | 2026-12-18 17:55 | new |
| DXCM | sell | 5 | - | stop | 2026-12-18 16:16 | new |
| OTTR | sell | 13 | - | stop | 2026-12-18 15:51 | new |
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
| 1 | @sudharshan-nn | 1 | 100% | +$854.90 | 78 |
| 2 | @nivychu | 1 | 0% | $-82.96 | 78 |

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
