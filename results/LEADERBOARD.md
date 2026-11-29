# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1809 windows, 41367 settled trades, 412 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 911 | 33.6 | 35.2 | $-818.47 | -9.0% | $181.53 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4031 | 50.7 | 49.8 | $-1077.90 | -2.7% | $-77.90 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3342 | 51.3 | 50.9 | $-1321.17 | -4.0% | $-321.17 | -2.3 | done | losing for real |
| value_ev10 | 2127 | 37.9 | 39.0 | $-1375.80 | -6.5% | $-375.80 | -2.4 | done | losing for real |
| value_ev5 | 3164 | 39.9 | 40.9 | $-1924.72 | -6.1% | $-924.72 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3342 | 48.7 | 49.2 | $-1959.00 | -5.9% | $-959.00 | -3.4 | done | losing for real |
| trend_filter | 2392 | 48.2 | 50.3 | $-2256.19 | -9.4% | $-1256.19 | -4.7 | done | losing for real |
| coinflip | 6009 | 50.2 | 49.8 | $-2325.59 | -3.9% | $-1325.59 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4031 | 49.3 | 50.3 | $-2394.48 | -5.9% | $-1394.48 | -3.8 | done | losing for real |
| always_up | 6009 | 48.3 | 49.0 | $-3681.76 | -6.1% | $-2681.76 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6009 | 50.1 | 51.2 | $-3841.42 | -6.4% | $-2841.42 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11535 | 47.8 | 48.4 | $-6839.94 |
| ETH | 12522 | 47.8 | 47.4 | $-6552.33 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
