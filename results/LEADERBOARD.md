# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1761 windows, 40674 settled trades, 351 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 892 | 33.9 | 35.2 | $-743.18 | -8.3% | $256.82 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3963 | 50.7 | 49.8 | $-1052.38 | -2.7% | $-52.38 | -1.7 | done | can't tell from luck |
| value_ev10 | 2088 | 38.1 | 39.0 | $-1266.31 | -6.1% | $-266.31 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3287 | 51.1 | 50.9 | $-1404.79 | -4.3% | $-404.79 | -2.5 | done | losing for real |
| value_ev5 | 3104 | 40.1 | 40.9 | $-1759.85 | -5.7% | $-759.85 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3287 | 48.9 | 49.2 | $-1815.01 | -5.5% | $-815.01 | -3.1 | done | losing for real |
| trend_filter | 2354 | 48.3 | 50.3 | $-2180.52 | -9.3% | $-1180.52 | -4.6 | done | losing for real |
| coinflip | 5912 | 50.2 | 49.9 | $-2315.52 | -3.9% | $-1315.52 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3963 | 49.3 | 50.2 | $-2354.90 | -5.9% | $-1354.90 | -3.8 | done | losing for real |
| always_up | 5912 | 48.4 | 49.0 | $-3559.71 | -6.0% | $-2559.71 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5912 | 50.2 | 51.3 | $-3754.39 | -6.4% | $-2754.39 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11199 | 47.9 | 48.5 | $-6240.05 |
| ETH | 12165 | 47.8 | 47.5 | $-6382.29 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
