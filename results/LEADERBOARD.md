# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 1:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1797 windows, 41191 settled trades, 368 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 906 | 33.7 | 35.2 | $-801.57 | -8.8% | $198.43 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4017 | 50.7 | 49.8 | $-1071.98 | -2.7% | $-71.98 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3326 | 51.3 | 50.9 | $-1314.74 | -4.0% | $-314.74 | -2.3 | done | losing for real |
| value_ev10 | 2118 | 37.9 | 39.0 | $-1358.71 | -6.4% | $-358.71 | -2.4 | done | losing for real |
| value_ev5 | 3151 | 40.0 | 40.9 | $-1890.76 | -6.0% | $-890.76 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3326 | 48.7 | 49.2 | $-1945.62 | -5.8% | $-945.62 | -3.4 | done | losing for real |
| trend_filter | 2378 | 48.1 | 50.2 | $-2262.51 | -9.5% | $-1262.51 | -4.8 | done | losing for real |
| coinflip | 5984 | 50.2 | 49.8 | $-2310.54 | -3.9% | $-1310.54 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4017 | 49.3 | 50.2 | $-2393.30 | -6.0% | $-1393.30 | -3.8 | done | losing for real |
| always_up | 5984 | 48.4 | 49.0 | $-3552.30 | -5.9% | $-2552.30 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5984 | 50.1 | 51.2 | $-3810.37 | -6.4% | $-2810.37 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11452 | 47.8 | 48.4 | $-6642.57 |
| ETH | 12429 | 47.8 | 47.4 | $-6485.59 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
