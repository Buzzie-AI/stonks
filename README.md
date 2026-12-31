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
| REGN | 2.0 | $737.32 | $1,038.25 | $2,076.50 | +$601.86 | +40.8% |
| DLR | 6.0 | $164.50 | $169.92 | $1,019.52 | +$32.49 | +3.3% |
| DAL | 12.0 | $82.03 | $84.03 | $1,008.36 | +$24.00 | +2.4% |
| GM | 11.0 | $84.80 | $90.19 | $992.13 | +$59.33 | +6.4% |
| BTI | 17.0 | $57.72 | $57.93 | $984.81 | +$3.57 | +0.4% |
| BKR | 20.0 | $47.94 | $48.58 | $971.60 | +$12.87 | +1.3% |
| OTTR | 13.0 | $72.41 | $71.20 | $925.60 | $-15.73 | -1.7% |
| KKR | 10.0 | $91.43 | $91.36 | $913.60 | $-0.70 | -0.1% |
| CNM | 24.0 | $39.56 | $37.11 | $890.64 | $-58.72 | -6.2% |
| ABBV | 3.0 | $273.24 | $292.05 | $876.15 | +$56.44 | +6.9% |
| J | 6.0 | $142.60 | $143.87 | $863.22 | +$7.64 | +0.9% |
| VST | 6.0 | $147.78 | $142.18 | $853.08 | $-33.63 | -3.8% |
| ESLT | 1.0 | $842.67 | $852.13 | $852.13 | +$9.46 | +1.1% |
| NET | 2.0 | $327.67 | $422.61 | $845.22 | +$189.88 | +29.0% |
| UNH | 2.0 | $336.70 | $349.53 | $699.06 | +$25.66 | +3.8% |
| LMT | 1.0 | $584.16 | $634.31 | $634.31 | +$50.15 | +8.6% |
| SLB | 12.0 | $42.22 | $47.07 | $564.84 | +$58.24 | +11.5% |
| NUE | 2.0 | $251.82 | $278.15 | $556.30 | +$52.67 | +10.5% |
| DRS | 14.0 | $36.50 | $38.20 | $534.80 | +$23.80 | +4.7% |
| NEXT | 80.0 | $5.99 | $6.61 | $528.80 | +$49.80 | +10.4% |
| TAK | 23.0 | $21.59 | $21.84 | $502.20 | +$5.52 | +1.1% |
| VG | 43.0 | $11.46 | $11.56 | $497.08 | +$4.51 | +0.9% |
| GILD | 3.0 | $161.87 | $164.59 | $493.77 | +$8.16 | +1.7% |
| HLN | 53.0 | $9.39 | $9.22 | $488.66 | $-9.28 | -1.9% |
| NVTS | 72.0 | $6.90 | $6.75 | $486.00 | $-10.61 | -2.1% |
| BLCO | 25.0 | $19.54 | $19.28 | $482.00 | $-6.62 | -1.4% |
| BA | 3.0 | $161.56 | $160.55 | $481.65 | $-3.04 | -0.6% |
| ARQT | 15.0 | $33.03 | $32.05 | $480.75 | $-14.73 | -3.0% |
| SNY | 9.0 | $53.15 | $53.25 | $479.25 | +$0.94 | +0.2% |
| VTRS | 25.0 | $19.79 | $18.99 | $474.66 | $-20.09 | -4.1% |
| MRVL | 3.0 | $158.53 | $157.92 | $473.76 | $-1.83 | -0.4% |
| AMD | 1.0 | $467.12 | $473.00 | $473.00 | +$5.88 | +1.3% |
| SKHY | 4.0 | $120.91 | $116.65 | $466.60 | $-17.03 | -3.5% |
| MAS | 6.0 | $76.93 | $76.33 | $457.98 | $-3.60 | -0.8% |
| UPS | 4.0 | $115.36 | $114.45 | $457.80 | $-3.64 | -0.8% |
| TECK | 9.0 | $50.27 | $48.33 | $434.97 | $-17.50 | -3.9% |
| CVX | 2.0 | $203.05 | $213.30 | $426.60 | +$20.51 | +5.0% |
| RTX | 2.0 | $197.30 | $209.30 | $418.60 | +$24.00 | +6.1% |
| SNPS | 1.0 | $425.40 | $412.00 | $412.00 | $-13.40 | -3.1% |
| KLAC | 3.0 | $137.88 | $137.27 | $411.81 | $-1.83 | -0.4% |
| DXCM | 5.0 | $73.23 | $82.01 | $410.05 | +$43.91 | +12.0% |
| NVDA | 3.0 | $135.00 | $136.38 | $409.14 | +$4.16 | +1.0% |
| TSLA | 1.0 | $388.58 | $386.90 | $386.90 | $-1.68 | -0.4% |
| LRCX | 2.0 | $176.61 | $176.04 | $352.08 | $-1.14 | -0.3% |
| T | 12.0 | $22.27 | $24.18 | $290.16 | +$22.98 | +8.6% |
| MDA | 8.0 | $30.32 | $32.20 | $257.60 | +$15.01 | +6.2% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,021.01  
**Cash:** $5,025.27  
**Total P&L:** +$1,178.64 (+4.2%)  
**Positions:** 47  
*Last updated: 2026-12-31T01:36:41.480524+00:00*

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
| MDA | sell | 8 | - | stop | 2026-12-21 17:56 | new |
| BKR | sell | 20 | - | stop | 2026-12-21 17:56 | new |
| ARQT | sell | 15 | - | stop | 2026-12-21 15:50 | new |
| CVX | sell | 2 | - | stop | 2026-12-21 15:14 | new |
| DAL | sell | 12 | - | stop | 2026-12-21 15:14 | new |
| VST | sell | 6 | - | stop | 2026-12-21 15:13 | new |
| REGN | sell | 2 | - | stop | 2026-12-21 15:12 | new |
| DRS | sell | 14 | - | stop | 2026-12-21 14:35 | new |
| DXCM | sell | 5 | - | stop | 2026-12-18 16:16 | new |
| KKR | sell | 10 | - | stop | 2026-12-18 15:13 | new |
| DLR | sell | 6 | - | stop | 2026-12-18 14:40 | new |
| ESLT | sell | 1 | - | stop | 2026-12-17 17:55 | new |
| J | sell | 6 | - | stop | 2026-12-16 16:02 | new |
| UNH | sell | 2 | - | stop | 2026-12-16 15:13 | new |
| BTI | sell | 17 | - | stop | 2026-12-15 15:17 | new |
| CNM | sell | 24 | - | stop | 2026-12-08 17:59 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$865.10 | 78 |
| 2 | @nivychu | 1 | 0% | $-69.29 | 78 |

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
