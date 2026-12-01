# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 7:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1967 windows, 43689 settled trades, 370 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 989 | 34.6 | 35.3 | $-646.74 | -6.5% | $353.26 | -1.6 | done | can't tell from luck |
| value_ev10 | 2272 | 39.0 | 39.0 | $-906.41 | -4.0% | $93.59 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4244 | 50.4 | 49.7 | $-1222.09 | -2.9% | $-222.09 | -1.9 | done | can't tell from luck |
| value_ev5 | 3373 | 40.8 | 41.0 | $-1451.60 | -4.3% | $-451.60 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3535 | 51.1 | 50.9 | $-1472.33 | -4.2% | $-472.33 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3535 | 48.9 | 49.1 | $-1873.34 | -5.3% | $-873.34 | -3.1 | done | losing for real |
| trend_filter | 2519 | 48.5 | 50.2 | $-2171.06 | -8.6% | $-1171.06 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4244 | 49.6 | 50.2 | $-2239.76 | -5.3% | $-1239.76 | -3.5 | done | losing for real |
| coinflip | 6326 | 50.3 | 49.9 | $-2327.82 | -3.7% | $-1327.82 | -2.9 | done | losing for real |
| always_up | 6326 | 48.5 | 49.0 | $-3495.71 | -5.5% | $-2495.71 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6326 | 50.1 | 51.2 | $-3839.83 | -6.1% | $-2839.83 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12656 | 48.1 | 48.4 | $-6261.24 |
| ETH | 13723 | 48.1 | 47.4 | $-5801.22 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
