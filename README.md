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
| REGN | 2.0 | $737.32 | $1,051.94 | $2,103.88 | +$629.24 | +42.7% |
| SLB | 23.0 | $42.22 | $47.55 | $1,093.60 | +$122.62 | +12.6% |
| DLR | 6.0 | $164.50 | $174.65 | $1,047.90 | +$60.87 | +6.2% |
| DAL | 12.0 | $82.03 | $84.30 | $1,011.60 | +$27.24 | +2.8% |
| GM | 11.0 | $84.80 | $91.61 | $1,007.72 | +$74.92 | +8.0% |
| BTI | 17.0 | $57.72 | $59.01 | $1,003.17 | +$21.93 | +2.2% |
| STM | 22.0 | $43.12 | $44.76 | $984.72 | +$35.97 | +3.8% |
| BKR | 20.0 | $47.94 | $48.70 | $974.00 | +$15.27 | +1.6% |
| MRK | 7.0 | $135.35 | $138.86 | $972.02 | +$24.58 | +2.6% |
| OTTR | 13.0 | $72.41 | $73.33 | $953.29 | +$11.96 | +1.3% |
| KKR | 10.0 | $91.43 | $94.18 | $941.80 | +$27.50 | +3.0% |
| CNM | 24.0 | $39.56 | $38.46 | $923.04 | $-26.32 | -2.8% |
| VST | 6.0 | $147.78 | $148.85 | $893.10 | +$6.39 | +0.7% |
| J | 6.0 | $142.60 | $147.57 | $885.42 | +$29.84 | +3.5% |
| ABBV | 3.0 | $273.24 | $292.62 | $877.86 | +$58.15 | +7.1% |
| ESLT | 1.0 | $842.67 | $833.98 | $833.98 | $-8.69 | -1.0% |
| NET | 2.0 | $327.67 | $396.74 | $793.47 | +$138.13 | +21.1% |
| UNH | 2.0 | $336.70 | $350.40 | $700.80 | +$27.41 | +4.1% |
| LMT | 1.0 | $584.16 | $624.25 | $624.25 | +$40.09 | +6.9% |
| T | 24.0 | $22.27 | $24.44 | $586.53 | +$52.17 | +9.8% |
| NUE | 2.0 | $251.82 | $275.76 | $551.52 | +$47.89 | +9.5% |
| NEXT | 80.0 | $5.99 | $6.77 | $541.60 | +$62.60 | +13.1% |
| ONDS | 105.0 | $4.72 | $5.15 | $540.75 | +$45.49 | +9.2% |
| DRS | 14.0 | $36.50 | $37.75 | $528.50 | +$17.50 | +3.4% |
| NVTS | 72.0 | $6.90 | $7.04 | $506.88 | +$10.27 | +2.1% |
| HLN | 53.0 | $9.39 | $9.44 | $500.32 | +$2.38 | +0.5% |
| VG | 43.0 | $11.46 | $11.56 | $497.08 | +$4.51 | +0.9% |
| TAK | 23.0 | $21.59 | $21.55 | $495.65 | $-1.03 | -0.2% |
| GILD | 3.0 | $161.87 | $163.97 | $491.91 | +$6.30 | +1.3% |
| BLCO | 25.0 | $19.54 | $19.65 | $491.25 | +$2.63 | +0.5% |
| VTRS | 25.0 | $19.79 | $19.60 | $490.00 | $-4.75 | -1.0% |
| SNY | 9.0 | $53.15 | $54.19 | $487.71 | +$9.40 | +2.0% |
| ARQT | 15.0 | $33.03 | $32.41 | $486.19 | $-9.29 | -1.9% |
| BA | 3.0 | $161.56 | $161.98 | $485.94 | +$1.25 | +0.3% |
| MRVL | 3.0 | $158.53 | $159.92 | $479.76 | +$4.17 | +0.9% |
| AMD | 1.0 | $467.12 | $479.50 | $479.50 | +$12.38 | +2.6% |
| MAS | 6.0 | $76.93 | $77.62 | $465.72 | +$4.14 | +0.9% |
| TECK | 9.0 | $50.27 | $48.56 | $437.04 | $-15.44 | -3.4% |
| SNPS | 1.0 | $425.40 | $424.49 | $424.49 | $-0.91 | -0.2% |
| RTX | 2.0 | $197.30 | $211.38 | $422.76 | +$28.16 | +7.1% |
| NVDA | 3.0 | $135.00 | $140.86 | $422.58 | +$17.59 | +4.3% |
| CVX | 2.0 | $203.05 | $210.10 | $420.20 | +$14.10 | +3.5% |
| KLAC | 3.0 | $137.88 | $138.66 | $415.98 | +$2.34 | +0.6% |
| DXCM | 5.0 | $73.23 | $81.77 | $408.85 | +$42.71 | +11.7% |
| TSLA | 1.0 | $388.58 | $392.14 | $392.14 | +$3.56 | +0.9% |
| LRCX | 2.0 | $176.61 | $178.09 | $356.18 | +$2.96 | +0.8% |
| COF | 2.0 | $171.57 | $171.88 | $343.76 | +$0.62 | +0.2% |
| PFS | 16.0 | $19.09 | $19.28 | $308.48 | +$3.10 | +1.0% |
| MDA | 8.0 | $30.32 | $32.32 | $258.56 | +$15.97 | +6.6% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $34,403.62  
**Cash:** $2,060.18  
**Total P&L:** +$1,699.86 (+5.5%)  
**Positions:** 50  
*Last updated: 2026-12-25T01:13:01.029506+00:00*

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
| 1 | @sudharshan-nn | 1 | 100% | +$855.20 | 78 |
| 2 | @nivychu | 1 | 0% | $-74.79 | 78 |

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
