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
| WMT | 15.0 | $125.31 | $129.50 | $1,942.50 | +$62.92 | +3.4% |
| REGN | 2.0 | $737.32 | $968.00 | $1,936.00 | +$461.36 | +31.3% |
| IESC | 10.0 | $168.97 | $191.00 | $1,910.00 | +$220.25 | +13.0% |
| LOW | 8.0 | $217.92 | $236.97 | $1,895.76 | +$152.36 | +8.7% |
| LNG | 6.0 | $309.90 | $312.38 | $1,874.28 | +$14.85 | +0.8% |
| PRVA | 60.0 | $25.71 | $25.90 | $1,554.00 | +$11.40 | +0.7% |
| ADSK | 6.0 | $250.77 | $241.58 | $1,449.48 | $-55.14 | -3.7% |
| PANW | 3.0 | $344.05 | $393.28 | $1,179.84 | +$147.69 | +14.3% |
| NBIS | 12.0 | $77.92 | $96.62 | $1,159.44 | +$224.40 | +24.0% |
| CRWD | 5.0 | $204.95 | $231.00 | $1,155.00 | +$130.27 | +12.7% |
| MRK | 7.0 | $133.62 | $142.32 | $996.24 | +$60.90 | +6.5% |
| BBIO | 10.0 | $87.39 | $90.92 | $909.20 | +$35.30 | +4.0% |
| ABBV | 3.0 | $273.24 | $291.15 | $873.45 | +$53.74 | +6.6% |
| JNJ | 3.0 | $270.38 | $272.45 | $817.35 | +$6.20 | +0.8% |
| SJM | 6.0 | $130.50 | $130.46 | $782.76 | $-0.27 | -0.0% |
| DIS | 6.0 | $121.16 | $128.34 | $770.04 | +$43.11 | +5.9% |
| UNH | 2.0 | $332.69 | $355.00 | $710.00 | +$44.61 | +6.7% |
| ADI | 2.0 | $319.11 | $352.48 | $704.96 | +$66.74 | +10.5% |
| TEM | 11.0 | $52.23 | $61.88 | $680.68 | +$106.20 | +18.5% |
| HPE | 15.0 | $39.60 | $45.20 | $678.00 | +$84.00 | +14.1% |
| YPF | 18.0 | $33.15 | $33.93 | $610.74 | +$14.06 | +2.4% |
| SPCX | 4.0 | $127.27 | $137.70 | $550.80 | +$41.72 | +8.2% |
| TU | 46.0 | $9.60 | $10.56 | $485.76 | +$44.17 | +10.0% |
| 737CVR019 | 4.064262182 | $0.00 | $0.00 | $0.00 | +$0.00 | +0.0% |

**Portfolio Value:** $31,007.80  
**Cash:** $5,381.52  
**Total P&L:** +$1,970.84 (+8.3%)  
**Positions:** 24  
*Last updated: 2026-12-01T09:50:19.997019+00:00*

### Pending Orders

| Symbol | Side | Qty | Notional | Type | Submitted | Status |
|--------|------|-----|----------|------|-----------|--------|
| TEM | sell | 11 | - | stop | 2026-11-30 20:55 | new |
| DIS | sell | 6 | - | stop | 2026-11-30 18:20 | new |
| YPF | sell | 18 | - | stop | 2026-11-30 17:51 | new |
| LNG | sell | 6 | - | stop | 2026-11-30 17:51 | new |
| HPE | sell | 15 | - | stop | 2026-11-30 16:20 | new |
| ADI | sell | 2 | - | stop | 2026-11-30 16:20 | new |
| PANW | sell | 3 | - | stop | 2026-11-30 16:05 | new |
| SPCX | sell | 4 | - | stop | 2026-11-30 15:55 | new |
| CRWD | sell | 5 | - | stop | 2026-11-30 15:40 | new |
| UNH | sell | 2 | - | stop | 2026-11-30 15:21 | new |
| NBIS | sell | 12 | - | stop | 2026-11-30 15:20 | new |
| MRK | sell | 7 | - | stop | 2026-11-30 15:20 | new |
| IESC | sell | 10 | - | stop | 2026-11-30 15:20 | new |
| PRVA | sell | 60 | - | stop | 2026-11-25 18:45 | new |
| BBIO | sell | 10 | - | stop | 2026-11-25 17:59 | new |
| ADSK | sell | 6 | - | stop | 2026-11-25 17:59 | new |
| REGN | sell | 2 | - | stop | 2026-11-25 17:56 | new |
| ABBV | sell | 3 | - | stop | 2026-11-25 17:51 | new |
| TU | sell | 46 | - | stop | 2026-11-25 17:10 | new |
| LOW | sell | 8 | - | stop | 2026-11-25 17:05 | new |
| WMT | sell | 15 | - | stop | 2026-11-24 17:42 | new |
| SJM | sell | 6 | - | stop | 2026-11-24 15:09 | new |
| JNJ | sell | 3 | - | stop | 2026-11-20 17:49 | new |

<!-- PORTFOLIO_END -->

## Contributor Leaderboard

<!-- LEADERBOARD_START -->
| # | Contributor | Trades | Win Rate | Total P&L | Avg AI Score |
|---|-------------|--------|----------|-----------|--------------|
| 1 | @sudharshan-nn | 1 | 100% | +$628.10 | 78 |
| 2 | @nivychu | 1 | 0% | $-33.77 | 78 |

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
