# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 9:05 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1828 windows, 41662 settled trades, 435 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4062 | 50.6 | 49.7 | $-1084.79 | -2.7% | $-84.79 | -1.7 | done | can't tell from luck |
| value_ev10 | 2142 | 38.1 | 39.0 | $-1277.24 | -6.0% | $-277.24 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3369 | 51.3 | 50.9 | $-1326.45 | -3.9% | $-326.45 | -2.3 | done | losing for real |
| value_ev5 | 3186 | 40.1 | 40.9 | $-1818.51 | -5.7% | $-818.51 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3369 | 48.7 | 49.1 | $-1927.06 | -5.7% | $-927.06 | -3.3 | done | losing for real |
| trend_filter | 2414 | 48.3 | 50.2 | $-2204.49 | -9.1% | $-1204.49 | -4.6 | done | losing for real |
| coinflip | 6047 | 50.2 | 49.8 | $-2309.09 | -3.8% | $-1309.09 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4062 | 49.4 | 50.3 | $-2392.62 | -5.9% | $-1392.62 | -3.8 | done | losing for real |
| always_up | 6047 | 48.4 | 49.0 | $-3532.41 | -5.8% | $-2532.41 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6047 | 50.1 | 51.2 | $-3797.89 | -6.3% | $-2797.89 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11682 | 47.9 | 48.4 | $-6532.00 |
| ETH | 12670 | 47.9 | 47.4 | $-6349.59 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
