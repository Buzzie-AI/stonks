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
| REGN | 2.0 | $737.32 | $1,048.30 | $2,096.60 | +$621.96 | +42.2% |
| DLR | 6.0 | $164.50 | $171.59 | $1,029.54 | +$42.51 | +4.3% |
| GM | 11.0 | $84.80 | $90.81 | $998.91 | +$66.12 | +7.1% |
| DAL | 12.0 | $82.03 | $83.05 | $996.60 | +$12.24 | +1.2% |
| BTI | 17.0 | $57.72 | $58.09 | $987.53 | +$6.29 | +0.6% |
| STM | 22.0 | $43.12 | $44.73 | $984.06 | +$35.31 | +3.7% |
| BKR | 20.0 | $47.94 | $49.14 | $982.80 | +$24.07 | +2.5% |
| OTTR | 13.0 | $72.41 | $72.67 | $944.71 | +$3.38 | +0.4% |
| KKR | 10.0 | $91.43 | $93.26 | $932.60 | +$18.30 | +2.0% |
| CNM | 24.0 | $39.56 | $37.69 | $904.56 | $-44.80 | -4.7% |
| ABBV | 3.0 | $273.24 | $295.25 | $885.75 | +$66.04 | +8.1% |
| VST | 6.0 | $147.78 | $147.00 | $882.00 | $-4.71 | -0.5% |
| J | 6.0 | $142.60 | $145.29 | $871.74 | +$16.16 | +1.9% |
| ESLT | 1.0 | $842.67 | $840.85 | $840.85 | $-1.82 | -0.2% |
| NET | 2.0 | $327.67 | $400.00 | $800.00 | +$144.66 | +22.1% |
| UNH | 2.0 | $336.70 | $353.91 | $707.83 | +$34.43 | +5.1% |
| LMT | 1.0 | $584.16 | $627.32 | $627.32 | +$43.16 | +7.4% |
| SLB | 12.0 | $42.22 | $47.66 | $571.92 | +$65.32 | +12.9% |
| NUE | 2.0 | $251.82 | $283.85 | $567.70 | +$64.07 | +12.7% |
| NEXT | 80.0 | $5.99 | $6.95 | $556.00 | +$77.00 | +16.1% |
| DRS | 14.0 | $36.50 | $37.82 | $529.48 | +$18.48 | +3.6% |
| TAK | 23.0 | $21.59 | $21.85 | $502.55 | +$5.87 | +1.2% |
| VG | 43.0 | $11.46 | $11.65 | $500.95 | +$8.38 | +1.7% |
| GILD | 3.0 | $161.87 | $166.00 | $498.00 | +$12.39 | +2.5% |
| NVTS | 72.0 | $6.90 | $6.91 | $497.52 | +$0.91 | +0.2% |
| ARQT | 15.0 | $33.03 | $33.02 | $495.30 | $-0.18 | -0.0% |
| HLN | 53.0 | $9.39 | $9.29 | $492.37 | $-5.57 | -1.1% |
| SNY | 9.0 | $53.15 | $53.69 | $483.21 | +$4.91 | +1.0% |
| BLCO | 25.0 | $19.54 | $19.32 | $483.00 | $-5.62 | -1.1% |
| BA | 3.0 | $161.56 | $160.60 | $481.80 | $-2.89 | -0.6% |
| VTRS | 25.0 | $19.79 | $19.20 | $479.94 | $-14.80 | -3.0% |
| AMD | 1.0 | $467.12 | $479.86 | $479.86 | +$12.74 | +2.7% |
| MRVL | 3.0 | $158.53 | $159.95 | $479.85 | +$4.26 | +0.9% |
| SKHY | 4.0 | $120.91 | $117.40 | $469.60 | $-14.03 | -2.9% |
| UPS | 4.0 | $115.36 | $115.86 | $463.44 | +$2.00 | +0.4% |
| MAS | 6.0 | $76.93 | $77.06 | $462.36 | +$0.78 | +0.2% |
| TECK | 9.0 | $50.27 | $48.69 | $438.21 | $-14.27 | -3.1% |
| CVX | 2.0 | $203.05 | $215.22 | $430.44 | +$24.35 | +6.0% |
| NVDA | 3.0 | $135.00 | $140.43 | $421.29 | +$16.30 | +4.0% |
| KLAC | 3.0 | $137.88 | $139.80 | $419.40 | +$5.76 | +1.4% |
| SNPS | 1.0 | $425.40 | $418.80 | $418.80 | $-6.60 | -1.6% |
| RTX | 2.0 | $197.30 | $208.96 | $417.92 | +$23.32 | +5.9% |
| DXCM | 5.0 | $73.23 | $82.13 | $410.65 | +$44.51 | +12.2% |
| TSLA | 1.0 | $388.58 | $385.40 | $385.40 | $-3.18 | -0.8% |
| LRCX | 2.0 | $176.61 | $182.45 | $364.90 | +$11.68 | +3.3% |
| T | 12.0 | $22.27 | $24.40 | $292.82 | +$25.64 | +9.6% |
| MDA | 8.0 | $30.32 | $32.53 | $260.24 | +$17.65 | +7.3% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,279.39  
**Cash:** $4,051.07  
**Total P&L:** +$1,462.47 (+5.1%)  
**Positions:** 48  
*Last updated: 2026-12-30T01:49:49.344573+00:00*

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
| STM | sell | 22 | - | stop | 2026-12-18 14:50 | new |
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
| 1 | @sudharshan-nn | 1 | 100% | +$864.80 | 78 |
| 2 | @nivychu | 1 | 0% | $-79.48 | 78 |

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
