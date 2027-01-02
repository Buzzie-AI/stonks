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
| REGN | 2.0 | $737.32 | $1,026.73 | $2,053.46 | +$578.82 | +39.2% |
| DLR | 6.0 | $164.50 | $167.53 | $1,005.18 | +$18.15 | +1.8% |
| GM | 11.0 | $84.80 | $90.31 | $993.41 | +$60.62 | +6.5% |
| BTI | 17.0 | $57.72 | $57.77 | $982.09 | +$0.85 | +0.1% |
| DAL | 12.0 | $82.03 | $81.71 | $980.52 | $-3.84 | -0.4% |
| BKR | 20.0 | $47.94 | $47.83 | $956.60 | $-2.13 | -0.2% |
| OTTR | 13.0 | $72.41 | $70.72 | $919.36 | $-21.97 | -2.3% |
| KKR | 10.0 | $91.43 | $90.00 | $900.00 | $-14.30 | -1.6% |
| ABBV | 3.0 | $273.24 | $290.78 | $872.34 | +$52.63 | +6.4% |
| J | 6.0 | $142.60 | $142.70 | $856.20 | +$0.62 | +0.1% |
| ESLT | 1.0 | $842.67 | $839.18 | $839.18 | $-3.49 | -0.4% |
| NET | 2.0 | $327.67 | $410.41 | $820.82 | +$165.48 | +25.2% |
| UNH | 2.0 | $336.70 | $350.10 | $700.20 | +$26.80 | +4.0% |
| LMT | 1.0 | $584.16 | $628.87 | $628.87 | +$44.71 | +7.7% |
| SLB | 12.0 | $42.22 | $46.65 | $559.80 | +$53.20 | +10.5% |
| NUE | 2.0 | $251.82 | $273.97 | $547.94 | +$44.31 | +8.8% |
| NEXT | 80.0 | $5.99 | $6.62 | $529.60 | +$50.60 | +10.6% |
| DRS | 14.0 | $36.50 | $37.17 | $520.38 | +$9.38 | +1.8% |
| VG | 43.0 | $11.46 | $11.54 | $496.22 | +$3.65 | +0.7% |
| TAK | 23.0 | $21.59 | $21.56 | $495.88 | $-0.81 | -0.2% |
| GILD | 3.0 | $161.87 | $163.84 | $491.52 | +$5.91 | +1.2% |
| HLN | 53.0 | $9.39 | $9.21 | $488.13 | $-9.80 | -2.0% |
| ARQT | 15.0 | $33.03 | $32.21 | $483.15 | $-12.33 | -2.5% |
| BLCO | 25.0 | $19.54 | $19.17 | $479.25 | $-9.37 | -1.9% |
| SNY | 9.0 | $53.15 | $53.22 | $478.98 | +$0.68 | +0.1% |
| BA | 3.0 | $161.56 | $158.98 | $476.94 | $-7.75 | -1.6% |
| VTRS | 25.0 | $19.79 | $19.05 | $476.25 | $-18.50 | -3.7% |
| NVTS | 72.0 | $6.90 | $6.54 | $470.88 | $-25.73 | -5.2% |
| MRVL | 3.0 | $158.53 | $155.54 | $466.62 | $-8.97 | -1.9% |
| AMD | 1.0 | $467.12 | $466.37 | $466.37 | $-0.75 | -0.2% |
| SKHY | 4.0 | $120.91 | $115.24 | $460.96 | $-22.67 | -4.7% |
| UPS | 4.0 | $115.36 | $114.05 | $456.20 | $-5.24 | -1.1% |
| TECK | 9.0 | $50.27 | $50.43 | $453.87 | +$1.40 | +0.3% |
| MAS | 6.0 | $76.93 | $74.57 | $447.42 | $-14.16 | -3.1% |
| CVX | 2.0 | $203.05 | $215.87 | $431.74 | +$25.65 | +6.3% |
| RTX | 2.0 | $197.30 | $207.66 | $415.32 | +$20.72 | +5.2% |
| DXCM | 5.0 | $73.23 | $81.90 | $409.50 | +$43.36 | +11.8% |
| SNPS | 1.0 | $425.40 | $405.27 | $405.27 | $-20.13 | -4.7% |
| NVDA | 3.0 | $135.00 | $134.85 | $404.55 | $-0.43 | -0.1% |
| KLAC | 3.0 | $137.88 | $134.24 | $402.72 | $-10.92 | -2.6% |
| TSLA | 1.0 | $388.58 | $389.99 | $389.99 | +$1.41 | +0.4% |
| LRCX | 2.0 | $176.61 | $172.29 | $344.58 | $-8.64 | -2.5% |
| T | 12.0 | $22.27 | $24.27 | $291.24 | +$24.06 | +9.0% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $33,772.13  
**Cash:** $7,022.63  
**Total P&L:** +$1,011.05 (+3.9%)  
**Positions:** 44  
*Last updated: 2027-01-02T01:55:02.598755+00:00*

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
| 2 | @nivychu | 1 | 0% | $-83.03 | 78 |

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
