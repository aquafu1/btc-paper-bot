# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 1:05 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1892 windows, 42550 settled trades, 404 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 935 | 33.6 | 35.2 | $-856.52 | -9.2% | $143.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4145 | 50.4 | 49.7 | $-1206.64 | -2.9% | $-206.64 | -1.9 | done | can't tell from luck |
| value_ev10 | 2187 | 38.2 | 39.0 | $-1288.05 | -5.9% | $-288.05 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3447 | 51.3 | 50.9 | $-1292.88 | -3.8% | $-292.88 | -2.2 | done | losing for real |
| value_ev5 | 3263 | 40.3 | 41.0 | $-1807.63 | -5.5% | $-807.63 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3447 | 48.7 | 49.1 | $-1988.67 | -5.8% | $-988.67 | -3.4 | done | losing for real |
| trend_filter | 2459 | 48.4 | 50.2 | $-2196.27 | -8.9% | $-1196.27 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4145 | 49.6 | 50.3 | $-2297.22 | -5.5% | $-1297.22 | -3.6 | done | losing for real |
| coinflip | 6174 | 50.2 | 49.9 | $-2383.58 | -3.9% | $-1383.58 | -3.0 | done | losing for real |
| always_up | 6174 | 48.4 | 49.0 | $-3624.92 | -5.9% | $-2624.92 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6174 | 50.2 | 51.2 | $-3728.86 | -6.0% | $-2728.86 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12101 | 48.0 | 48.5 | $-6702.85 |
| ETH | 13139 | 47.9 | 47.4 | $-6384.17 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
