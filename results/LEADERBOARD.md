# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 1:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1750 windows, 40517 settled trades, 322 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 886 | 33.7 | 35.2 | $-778.76 | -8.8% | $221.24 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 3950 | 50.7 | 49.9 | $-1089.29 | -2.8% | $-89.29 | -1.7 | done | can't tell from luck |
| value_ev10 | 2075 | 37.9 | 39.0 | $-1363.79 | -6.6% | $-363.79 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3276 | 51.2 | 50.9 | $-1410.94 | -4.3% | $-410.94 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3276 | 48.8 | 49.2 | $-1865.97 | -5.7% | $-865.97 | -3.2 | done | losing for real |
| value_ev5 | 3087 | 39.9 | 40.9 | $-1907.02 | -6.2% | $-907.02 | -2.9 | done | losing for real |
| trend_filter | 2347 | 48.3 | 50.3 | $-2178.09 | -9.3% | $-1178.09 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3950 | 49.3 | 50.2 | $-2364.03 | -6.0% | $-1364.03 | -3.8 | done | losing for real |
| coinflip | 5890 | 50.1 | 49.8 | $-2376.53 | -4.0% | $-1376.53 | -3.1 | done | losing for real |
| always_up | 5890 | 48.4 | 49.0 | $-3499.69 | -5.9% | $-2499.69 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5890 | 50.1 | 51.3 | $-3753.28 | -6.4% | $-2753.28 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11125 | 47.9 | 48.5 | $-6391.48 |
| ETH | 12082 | 47.7 | 47.5 | $-6611.68 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
