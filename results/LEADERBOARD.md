# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 2:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1947 windows, 43414 settled trades, 376 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 978 | 34.6 | 35.2 | $-623.53 | -6.4% | $376.47 | -1.5 | done | can't tell from luck |
| value_ev10 | 2250 | 38.9 | 39.0 | $-907.92 | -4.0% | $92.08 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4221 | 50.4 | 49.7 | $-1241.31 | -2.9% | $-241.31 | -1.9 | done | can't tell from luck |
| value_ev5 | 3345 | 40.7 | 41.0 | $-1432.20 | -4.3% | $-432.20 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3520 | 51.1 | 50.9 | $-1450.27 | -4.1% | $-450.27 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3520 | 48.9 | 49.1 | $-1877.70 | -5.3% | $-877.70 | -3.1 | done | losing for real |
| trend_filter | 2507 | 48.4 | 50.2 | $-2205.33 | -8.8% | $-1205.33 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4221 | 49.6 | 50.3 | $-2212.15 | -5.2% | $-1212.15 | -3.4 | done | losing for real |
| coinflip | 6284 | 50.2 | 49.9 | $-2420.64 | -3.9% | $-1420.64 | -3.1 | done | losing for real |
| always_up | 6284 | 48.5 | 49.0 | $-3503.88 | -5.6% | $-2503.88 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6284 | 50.1 | 51.2 | $-3817.25 | -6.1% | $-2817.25 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12518 | 48.1 | 48.4 | $-6203.94 |
| ETH | 13586 | 48.0 | 47.4 | $-5904.02 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
