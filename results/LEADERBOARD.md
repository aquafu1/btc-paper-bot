# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1987 windows, 44004 settled trades, 405 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 1007 | 34.3 | 35.4 | $-749.58 | -7.4% | $250.42 | -1.8 | done | can't tell from luck |
| value_ev10 | 2300 | 38.8 | 39.0 | $-999.00 | -4.3% | $1.00 | -1.7 | done | can't tell from luck |
| reversal_15m_0.10pct | 4275 | 50.5 | 49.7 | $-1203.22 | -2.8% | $-203.22 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3559 | 51.1 | 50.8 | $-1481.06 | -4.2% | $-481.06 | -2.5 | done | losing for real |
| value_ev5 | 3402 | 40.7 | 41.0 | $-1533.04 | -4.5% | $-533.04 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3559 | 48.9 | 49.1 | $-1893.32 | -5.3% | $-893.32 | -3.2 | done | losing for real |
| trend_filter | 2535 | 48.4 | 50.2 | $-2193.92 | -8.7% | $-1193.92 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4275 | 49.5 | 50.2 | $-2317.09 | -5.4% | $-1317.09 | -3.6 | done | losing for real |
| coinflip | 6364 | 50.2 | 49.9 | $-2429.39 | -3.8% | $-1429.39 | -3.1 | done | losing for real |
| always_up | 6364 | 48.5 | 49.0 | $-3546.86 | -5.6% | $-2546.86 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6364 | 50.2 | 51.2 | $-3863.31 | -6.1% | $-2863.31 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12811 | 48.1 | 48.4 | $-6345.48 |
| ETH | 13883 | 48.0 | 47.3 | $-6280.07 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
