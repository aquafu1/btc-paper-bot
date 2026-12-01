# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 3:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1949 windows, 43442 settled trades, 364 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 979 | 34.6 | 35.3 | $-614.02 | -6.3% | $385.98 | -1.5 | done | can't tell from luck |
| value_ev10 | 2252 | 38.9 | 39.0 | $-908.41 | -4.0% | $91.59 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4224 | 50.4 | 49.7 | $-1251.80 | -3.0% | $-251.80 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3521 | 51.2 | 50.9 | $-1440.76 | -4.1% | $-440.76 | -2.5 | done | losing for real |
| value_ev5 | 3348 | 40.7 | 41.0 | $-1442.68 | -4.3% | $-442.68 | -2.1 | done | losing for real |
| momentum_60m_0.30pct | 3521 | 48.8 | 49.1 | $-1887.70 | -5.4% | $-887.70 | -3.2 | done | losing for real |
| momentum_15m_0.10pct | 4224 | 49.6 | 50.3 | $-2198.92 | -5.2% | $-1198.92 | -3.4 | done | losing for real |
| trend_filter | 2509 | 48.4 | 50.2 | $-2203.72 | -8.8% | $-1203.72 | -4.5 | done | losing for real |
| coinflip | 6288 | 50.2 | 49.9 | $-2417.41 | -3.8% | $-1417.41 | -3.1 | done | losing for real |
| always_up | 6288 | 48.5 | 49.0 | $-3463.97 | -5.5% | $-2463.97 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6288 | 50.2 | 51.2 | $-3796.85 | -6.0% | $-2796.85 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12530 | 48.1 | 48.4 | $-6181.55 |
| ETH | 13602 | 48.0 | 47.4 | $-5860.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
