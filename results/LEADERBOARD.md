# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 11:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1980 windows, 43891 settled trades, 386 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 998 | 34.6 | 35.3 | $-659.58 | -6.6% | $340.42 | -1.6 | done | can't tell from luck |
| value_ev10 | 2288 | 38.9 | 39.0 | $-922.59 | -4.0% | $77.41 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4265 | 50.5 | 49.7 | $-1209.56 | -2.8% | $-209.56 | -1.8 | done | can't tell from luck |
| value_ev5 | 3390 | 40.8 | 41.0 | $-1456.63 | -4.3% | $-456.63 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3551 | 51.1 | 50.8 | $-1496.40 | -4.2% | $-496.40 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3551 | 48.9 | 49.1 | $-1862.24 | -5.2% | $-862.24 | -3.1 | done | losing for real |
| trend_filter | 2530 | 48.5 | 50.2 | $-2177.51 | -8.6% | $-1177.51 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4265 | 49.5 | 50.2 | $-2273.80 | -5.3% | $-1273.80 | -3.5 | done | losing for real |
| coinflip | 6351 | 50.2 | 49.9 | $-2368.50 | -3.7% | $-1368.50 | -3.0 | done | losing for real |
| always_up | 6351 | 48.5 | 49.0 | $-3548.71 | -5.6% | $-2548.71 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6351 | 50.1 | 51.2 | $-3865.02 | -6.1% | $-2865.02 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12754 | 48.1 | 48.4 | $-6229.86 |
| ETH | 13827 | 48.0 | 47.4 | $-6026.43 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
