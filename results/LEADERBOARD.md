# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 8:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1729 windows, 40297 settled trades, 329 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 877 | 33.6 | 35.2 | $-795.97 | -9.1% | $204.03 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 3934 | 50.7 | 49.9 | $-1079.78 | -2.7% | $-79.78 | -1.7 | done | can't tell from luck |
| value_ev10 | 2059 | 37.8 | 39.0 | $-1387.74 | -6.7% | $-387.74 | -2.5 | done | losing for real |
| reversal_60m_0.30pct | 3270 | 51.2 | 50.9 | $-1404.56 | -4.3% | $-404.56 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3270 | 48.8 | 49.2 | $-1853.54 | -5.7% | $-853.54 | -3.2 | done | losing for real |
| value_ev5 | 3064 | 39.9 | 40.9 | $-1940.83 | -6.3% | $-940.83 | -3.0 | done | losing for real |
| trend_filter | 2342 | 48.3 | 50.3 | $-2178.14 | -9.3% | $-1178.14 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3934 | 49.3 | 50.2 | $-2344.75 | -6.0% | $-1344.75 | -3.8 | done | losing for real |
| coinflip | 5849 | 50.1 | 49.8 | $-2432.02 | -4.2% | $-1432.02 | -3.2 | done | losing for real |
| momentum_5m_0.00pct | 5849 | 50.2 | 51.3 | $-3600.69 | -6.2% | $-2600.69 | -4.8 | done | losing for real |
| always_up | 5849 | 48.3 | 49.0 | $-3629.42 | -6.2% | $-2629.42 | -4.7 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11022 | 47.9 | 48.5 | $-6486.90 |
| ETH | 11965 | 47.7 | 47.5 | $-6576.30 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
