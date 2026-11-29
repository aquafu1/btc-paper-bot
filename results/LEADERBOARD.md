# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 3:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1757 windows, 40611 settled trades, 360 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 890 | 33.7 | 35.2 | $-795.64 | -8.9% | $204.36 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 3958 | 50.7 | 49.9 | $-1118.53 | -2.8% | $-118.53 | -1.8 | done | can't tell from luck |
| value_ev10 | 2084 | 38.0 | 39.0 | $-1344.98 | -6.5% | $-344.98 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3281 | 51.1 | 50.9 | $-1460.94 | -4.5% | $-460.94 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3281 | 48.9 | 49.2 | $-1800.29 | -5.5% | $-800.29 | -3.1 | done | losing for real |
| value_ev5 | 3098 | 40.0 | 41.0 | $-1860.85 | -6.0% | $-860.85 | -2.8 | done | losing for real |
| trend_filter | 2349 | 48.4 | 50.3 | $-2151.25 | -9.2% | $-1151.25 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 3958 | 49.3 | 50.2 | $-2325.62 | -5.9% | $-1325.62 | -3.7 | done | losing for real |
| coinflip | 5904 | 50.2 | 49.9 | $-2334.12 | -4.0% | $-1334.12 | -3.0 | done | losing for real |
| always_up | 5904 | 48.4 | 49.0 | $-3595.86 | -6.1% | $-2595.86 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5904 | 50.2 | 51.3 | $-3713.21 | -6.3% | $-2713.21 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11171 | 47.9 | 48.5 | $-6373.86 |
| ETH | 12130 | 47.8 | 47.5 | $-6543.18 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
