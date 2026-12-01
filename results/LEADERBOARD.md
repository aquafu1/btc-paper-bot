# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1984 windows, 43945 settled trades, 415 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 1001 | 34.5 | 35.3 | $-689.58 | -6.9% | $310.42 | -1.7 | done | can't tell from luck |
| value_ev10 | 2294 | 38.9 | 39.0 | $-939.00 | -4.1% | $61.00 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4270 | 50.5 | 49.7 | $-1197.45 | -2.8% | $-197.45 | -1.8 | done | can't tell from luck |
| value_ev5 | 3396 | 40.8 | 41.0 | $-1473.04 | -4.3% | $-473.04 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3554 | 51.1 | 50.8 | $-1477.78 | -4.2% | $-477.78 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3554 | 48.9 | 49.1 | $-1876.91 | -5.3% | $-876.91 | -3.1 | done | losing for real |
| trend_filter | 2532 | 48.4 | 50.2 | $-2197.51 | -8.7% | $-1197.51 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4270 | 49.5 | 50.2 | $-2300.68 | -5.4% | $-1300.68 | -3.5 | done | losing for real |
| coinflip | 6358 | 50.2 | 49.9 | $-2420.40 | -3.8% | $-1420.40 | -3.0 | done | losing for real |
| always_up | 6358 | 48.5 | 49.0 | $-3520.10 | -5.5% | $-2520.10 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6358 | 50.1 | 51.2 | $-3870.14 | -6.1% | $-2870.14 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12782 | 48.1 | 48.4 | $-6239.39 |
| ETH | 13853 | 48.0 | 47.4 | $-6138.96 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
