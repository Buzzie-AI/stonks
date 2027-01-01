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
| REGN | 2.0 | $737.32 | $1,030.00 | $2,060.00 | +$585.36 | +39.7% |
| DLR | 6.0 | $164.50 | $167.53 | $1,005.18 | +$18.15 | +1.8% |
| GM | 11.0 | $84.80 | $90.22 | $992.37 | +$59.57 | +6.4% |
| BTI | 17.0 | $57.72 | $57.77 | $982.09 | +$0.85 | +0.1% |
| DAL | 12.0 | $82.03 | $81.60 | $979.20 | $-5.16 | -0.5% |
| BKR | 20.0 | $47.94 | $48.48 | $969.60 | +$10.87 | +1.1% |
| OTTR | 13.0 | $72.41 | $70.43 | $915.59 | $-25.74 | -2.7% |
| KKR | 10.0 | $91.43 | $90.00 | $900.00 | $-14.30 | -1.6% |
| ABBV | 3.0 | $273.24 | $291.89 | $875.68 | +$55.97 | +6.8% |
| J | 6.0 | $142.60 | $142.70 | $856.20 | +$0.62 | +0.1% |
| ESLT | 1.0 | $842.67 | $839.18 | $839.18 | $-3.49 | -0.4% |
| NET | 2.0 | $327.67 | $410.07 | $820.13 | +$164.79 | +25.1% |
| UNH | 2.0 | $336.70 | $348.59 | $697.18 | +$23.79 | +3.5% |
| LMT | 1.0 | $584.16 | $628.47 | $628.47 | +$44.31 | +7.6% |
| SLB | 12.0 | $42.22 | $46.07 | $552.84 | +$46.24 | +9.1% |
| NUE | 2.0 | $251.82 | $275.00 | $550.00 | +$46.37 | +9.2% |
| NEXT | 80.0 | $5.99 | $6.65 | $532.00 | +$53.00 | +11.1% |
| DRS | 14.0 | $36.50 | $37.17 | $520.38 | +$9.38 | +1.8% |
| VG | 43.0 | $11.46 | $11.60 | $498.80 | +$6.24 | +1.3% |
| GILD | 3.0 | $161.87 | $163.01 | $489.03 | +$3.42 | +0.7% |
| HLN | 53.0 | $9.39 | $9.21 | $488.13 | $-9.80 | -2.0% |
| ARQT | 15.0 | $33.03 | $32.28 | $484.20 | $-11.28 | -2.3% |
| TAK | 23.0 | $21.59 | $20.98 | $482.54 | $-14.14 | -2.9% |
| BLCO | 25.0 | $19.54 | $19.17 | $479.25 | $-9.37 | -1.9% |
| SNY | 9.0 | $53.15 | $53.22 | $478.98 | +$0.68 | +0.1% |
| VTRS | 25.0 | $19.79 | $18.99 | $474.75 | $-20.00 | -4.0% |
| BA | 3.0 | $161.56 | $158.25 | $474.75 | $-9.95 | -2.0% |
| NVTS | 72.0 | $6.90 | $6.55 | $471.28 | $-25.33 | -5.1% |
| MRVL | 3.0 | $158.53 | $155.04 | $465.13 | $-10.46 | -2.2% |
| AMD | 1.0 | $467.12 | $465.01 | $465.01 | $-2.11 | -0.5% |
| SKHY | 4.0 | $120.91 | $115.14 | $460.54 | $-23.09 | -4.8% |
| UPS | 4.0 | $115.36 | $113.57 | $454.28 | $-7.16 | -1.6% |
| TECK | 9.0 | $50.27 | $50.43 | $453.87 | +$1.40 | +0.3% |
| MAS | 6.0 | $76.93 | $74.57 | $447.42 | $-14.16 | -3.1% |
| CVX | 2.0 | $203.05 | $216.77 | $433.54 | +$27.44 | +6.8% |
| RTX | 2.0 | $197.30 | $207.39 | $414.78 | +$20.18 | +5.1% |
| DXCM | 5.0 | $73.23 | $81.90 | $409.50 | +$43.36 | +11.8% |
| SNPS | 1.0 | $425.40 | $405.08 | $405.08 | $-20.32 | -4.8% |
| NVDA | 3.0 | $135.00 | $134.45 | $403.35 | $-1.64 | -0.4% |
| KLAC | 3.0 | $137.88 | $133.96 | $401.89 | $-11.75 | -2.8% |
| TSLA | 1.0 | $388.58 | $389.60 | $389.60 | +$1.02 | +0.3% |
| LRCX | 2.0 | $176.61 | $171.86 | $343.72 | $-9.50 | -2.7% |
| T | 12.0 | $22.27 | $24.22 | $290.64 | +$23.46 | +8.8% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $33,758.78  
**Cash:** $7,022.63  
**Total P&L:** +$997.70 (+3.9%)  
**Positions:** 44  
*Last updated: 2027-01-01T01:51:17.400495+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| UPS | sell | 4 | - | stop | 2026-12-28 15:53 | new |
| ABBV | sell | 3 | - | stop | 2026-12-28 15:12 | new |
| SKHY | sell | 4 | - | stop | 2026-12-28 15:12 | new |
| T | sell | 12 | - | stop | 2026-12-28 15:10 | new |
| SLB | sell | 12 | - | stop | 2026-12-28 15:10 | new |
| OTTR | sell | 13 | - | stop | 2026-12-28 15:06 | new |
| NEXT | sell | 80 | - | stop | 2026-12-28 14:35 | new |
| RTX | sell | 2 | - | stop | 2026-12-23 20:41 | new |
| MAS | sell | 6 | - | stop | 2026-12-23 17:52 | new |
| BA | sell | 3 | - | stop | 2026-12-23 17:52 | new |
| TSLA | sell | 1 | - | stop | 2026-12-23 15:36 | new |
| NVTS | sell | 72 | - | stop | 2026-12-23 15:30 | new |
| HLN | sell | 53 | - | stop | 2026-12-23 15:11 | new |
| VG | sell | 43 | - | stop | 2026-12-23 15:11 | new |
| VTRS | sell | 25 | - | stop | 2026-12-23 15:10 | new |
| NUE | sell | 2 | - | stop | 2026-12-23 15:08 | new |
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
| BKR | sell | 20 | - | stop | 2026-12-21 17:56 | new |
| ARQT | sell | 15 | - | stop | 2026-12-21 15:50 | new |
| CVX | sell | 2 | - | stop | 2026-12-21 15:14 | new |
| DAL | sell | 12 | - | stop | 2026-12-21 15:14 | new |
| REGN | sell | 2 | - | stop | 2026-12-21 15:12 | new |
| DRS | sell | 14 | - | stop | 2026-12-21 14:35 | new |
| DXCM | sell | 5 | - | stop | 2026-12-18 16:16 | new |
| KKR | sell | 10 | - | stop | 2026-12-18 15:13 | new |
| DLR | sell | 6 | - | stop | 2026-12-18 14:40 | new |
| ESLT | sell | 1 | - | stop | 2026-12-17 17:55 | new |
| J | sell | 6 | - | stop | 2026-12-16 16:02 | new |
| UNH | sell | 2 | - | stop | 2026-12-16 15:13 | new |
| BTI | sell | 17 | - | stop | 2026-12-15 15:17 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$850.60 | 78 |
| 2 | @nivychu | 1 | 0% | $-75.81 | 78 |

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
