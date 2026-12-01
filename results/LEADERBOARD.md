# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 8:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1922 windows, 43047 settled trades, 453 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 955 | 33.9 | 35.2 | $-806.28 | -8.4% | $193.72 | -2.0 | done | can't tell from luck |
| value_ev10 | 2219 | 38.5 | 39.1 | $-1165.29 | -5.3% | $-165.29 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4190 | 50.5 | 49.7 | $-1197.29 | -2.9% | $-197.29 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3495 | 51.2 | 50.9 | $-1419.94 | -4.1% | $-419.94 | -2.4 | done | losing for real |
| value_ev5 | 3308 | 40.6 | 41.0 | $-1650.71 | -5.0% | $-650.71 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3495 | 48.8 | 49.1 | $-1887.47 | -5.4% | $-887.47 | -3.2 | done | losing for real |
| trend_filter | 2487 | 48.4 | 50.2 | $-2185.36 | -8.8% | $-1185.36 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4190 | 49.5 | 50.3 | $-2312.12 | -5.5% | $-1312.12 | -3.6 | done | losing for real |
| coinflip | 6236 | 50.3 | 49.9 | $-2334.02 | -3.7% | $-1334.02 | -3.0 | done | losing for real |
| always_up | 6236 | 48.5 | 49.0 | $-3572.24 | -5.7% | $-2572.24 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6236 | 50.2 | 51.2 | $-3794.91 | -6.1% | $-2794.91 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12334 | 48.1 | 48.4 | $-6471.67 |
| ETH | 13403 | 48.0 | 47.4 | $-6269.74 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
