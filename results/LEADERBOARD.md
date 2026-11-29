# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 2:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1801 windows, 41250 settled trades, 371 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 906 | 33.7 | 35.2 | $-801.57 | -8.8% | $198.43 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4021 | 50.7 | 49.8 | $-1050.43 | -2.6% | $-50.43 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3332 | 51.4 | 50.9 | $-1260.61 | -3.8% | $-260.61 | -2.2 | done | losing for real |
| value_ev10 | 2120 | 37.9 | 39.0 | $-1359.20 | -6.4% | $-359.20 | -2.4 | done | losing for real |
| value_ev5 | 3155 | 40.0 | 41.0 | $-1888.12 | -6.0% | $-888.12 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3332 | 48.6 | 49.2 | $-2005.62 | -6.0% | $-1005.62 | -3.5 | done | losing for real |
| coinflip | 5994 | 50.2 | 49.8 | $-2291.99 | -3.8% | $-1291.99 | -3.0 | done | losing for real |
| trend_filter | 2381 | 48.1 | 50.2 | $-2292.51 | -9.6% | $-1292.51 | -4.8 | done | losing for real |
| momentum_15m_0.10pct | 4021 | 49.3 | 50.2 | $-2413.79 | -6.0% | $-1413.79 | -3.8 | done | losing for real |
| always_up | 5994 | 48.4 | 49.0 | $-3592.02 | -6.0% | $-2592.02 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5994 | 50.1 | 51.2 | $-3837.74 | -6.4% | $-2837.74 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11481 | 47.8 | 48.4 | $-6667.76 |
| ETH | 12459 | 47.8 | 47.4 | $-6541.61 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
