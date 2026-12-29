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
| REGN | 2.0 | $737.32 | $1,040.00 | $2,080.00 | +$605.36 | +41.0% |
| DLR | 6.0 | $164.50 | $175.67 | $1,054.02 | +$66.99 | +6.8% |
| DAL | 12.0 | $82.03 | $83.51 | $1,002.08 | +$17.72 | +1.8% |
| BTI | 17.0 | $57.72 | $58.87 | $1,000.79 | +$19.55 | +2.0% |
| GM | 11.0 | $84.80 | $90.51 | $995.61 | +$62.82 | +6.7% |
| STM | 22.0 | $43.12 | $44.79 | $985.36 | +$36.61 | +3.9% |
| BKR | 20.0 | $47.94 | $48.72 | $974.40 | +$15.67 | +1.6% |
| OTTR | 13.0 | $72.41 | $73.31 | $953.03 | +$11.70 | +1.2% |
| KKR | 10.0 | $91.43 | $93.94 | $939.40 | +$25.10 | +2.7% |
| CNM | 24.0 | $39.56 | $38.08 | $913.92 | $-35.44 | -3.7% |
| VST | 6.0 | $147.78 | $148.00 | $888.00 | +$1.29 | +0.1% |
| J | 6.0 | $142.60 | $146.80 | $880.80 | +$25.22 | +3.0% |
| ABBV | 3.0 | $273.24 | $293.00 | $879.00 | +$59.29 | +7.2% |
| ESLT | 1.0 | $842.67 | $835.70 | $835.70 | $-6.97 | -0.8% |
| NET | 2.0 | $327.67 | $394.38 | $788.76 | +$133.42 | +20.4% |
| UNH | 2.0 | $336.70 | $354.86 | $709.72 | +$36.33 | +5.4% |
| LMT | 1.0 | $584.16 | $624.05 | $624.05 | +$39.89 | +6.8% |
| SLB | 12.0 | $42.22 | $47.19 | $566.28 | +$59.68 | +11.8% |
| NUE | 2.0 | $251.82 | $279.00 | $558.00 | +$54.37 | +10.8% |
| NEXT | 80.0 | $5.99 | $6.90 | $552.00 | +$73.00 | +15.2% |
| DRS | 14.0 | $36.50 | $37.34 | $522.76 | +$11.76 | +2.3% |
| NVTS | 72.0 | $6.90 | $7.04 | $506.88 | +$10.27 | +2.1% |
| HLN | 53.0 | $9.39 | $9.45 | $500.85 | +$2.92 | +0.6% |
| ARQT | 15.0 | $33.03 | $33.27 | $499.05 | +$3.57 | +0.7% |
| VG | 43.0 | $11.46 | $11.60 | $498.80 | +$6.24 | +1.3% |
| GILD | 3.0 | $161.87 | $165.50 | $496.50 | +$10.89 | +2.2% |
| TAK | 23.0 | $21.59 | $21.57 | $496.11 | $-0.57 | -0.1% |
| SKHY | 4.0 | $120.91 | $123.60 | $494.40 | +$10.77 | +2.2% |
| MRVL | 3.0 | $158.53 | $163.26 | $489.78 | +$14.19 | +3.0% |
| BLCO | 25.0 | $19.54 | $19.54 | $488.50 | $-0.12 | -0.0% |
| AMD | 1.0 | $467.12 | $486.72 | $486.72 | +$19.60 | +4.2% |
| BA | 3.0 | $161.56 | $162.00 | $486.00 | +$1.31 | +0.3% |
| VTRS | 25.0 | $19.79 | $19.30 | $482.50 | $-12.25 | -2.5% |
| SNY | 9.0 | $53.15 | $53.48 | $481.32 | +$3.02 | +0.6% |
| MAS | 6.0 | $76.93 | $77.10 | $462.60 | +$1.02 | +0.2% |
| UPS | 4.0 | $115.36 | $115.39 | $461.56 | +$0.12 | +0.0% |
| TECK | 9.0 | $50.27 | $49.60 | $446.40 | $-6.08 | -1.3% |
| NVDA | 3.0 | $135.00 | $142.47 | $427.41 | +$22.43 | +5.5% |
| CVX | 2.0 | $203.05 | $213.18 | $426.36 | +$20.27 | +5.0% |
| KLAC | 3.0 | $137.88 | $141.78 | $425.34 | +$11.70 | +2.8% |
| SNPS | 1.0 | $425.40 | $421.10 | $421.10 | $-4.30 | -1.0% |
| RTX | 2.0 | $197.30 | $210.25 | $420.50 | +$25.90 | +6.6% |
| DXCM | 5.0 | $73.23 | $81.76 | $408.80 | +$42.66 | +11.7% |
| TSLA | 1.0 | $388.58 | $386.00 | $386.00 | $-2.58 | -0.7% |
| LRCX | 2.0 | $176.61 | $187.50 | $375.00 | +$21.78 | +6.2% |
| T | 12.0 | $22.27 | $24.44 | $293.28 | +$26.10 | +9.8% |
| MDA | 8.0 | $30.32 | $32.65 | $261.20 | +$18.61 | +7.7% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,377.70  
**Cash:** $4,051.07  
**Total P&L:** +$1,560.78 (+5.4%)  
**Positions:** 48  
*Last updated: 2026-12-29T03:35:59.275114+00:00*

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
| 1 | @sudharshan-nn | 1 | 100% | +$850.90 | 78 |
| 2 | @nivychu | 1 | 0% | $-76.53 | 78 |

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
