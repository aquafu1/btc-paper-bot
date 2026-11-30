# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 9:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1830 windows, 41682 settled trades, 448 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4063 | 50.6 | 49.7 | $-1094.79 | -2.7% | $-94.79 | -1.7 | done | can't tell from luck |
| value_ev10 | 2143 | 38.1 | 39.0 | $-1266.52 | -5.9% | $-266.52 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3372 | 51.2 | 50.9 | $-1356.45 | -4.0% | $-356.45 | -2.4 | done | losing for real |
| value_ev5 | 3188 | 40.2 | 40.9 | $-1795.69 | -5.6% | $-795.69 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3372 | 48.8 | 49.1 | $-1893.94 | -5.6% | $-893.94 | -3.2 | done | losing for real |
| trend_filter | 2414 | 48.3 | 50.2 | $-2204.49 | -9.1% | $-1204.49 | -4.6 | done | losing for real |
| coinflip | 6050 | 50.2 | 49.8 | $-2296.70 | -3.8% | $-1296.70 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4063 | 49.4 | 50.3 | $-2381.89 | -5.9% | $-1381.89 | -3.8 | done | losing for real |
| always_up | 6050 | 48.5 | 49.0 | $-3499.29 | -5.8% | $-2499.29 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6050 | 50.1 | 51.2 | $-3827.89 | -6.3% | $-2827.89 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11687 | 47.9 | 48.4 | $-6521.13 |
| ETH | 12685 | 47.9 | 47.4 | $-6307.56 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
