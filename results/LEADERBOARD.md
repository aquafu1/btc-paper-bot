# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 1:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1942 windows, 43334 settled trades, 399 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 973 | 34.4 | 35.2 | $-649.40 | -6.7% | $350.60 | -1.6 | done | can't tell from luck |
| value_ev10 | 2243 | 38.8 | 39.0 | $-960.91 | -4.3% | $39.09 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4214 | 50.4 | 49.7 | $-1267.48 | -3.0% | $-267.48 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3515 | 51.2 | 50.9 | $-1442.25 | -4.1% | $-442.25 | -2.5 | done | losing for real |
| value_ev5 | 3336 | 40.7 | 41.0 | $-1465.18 | -4.4% | $-465.18 | -2.1 | done | losing for real |
| momentum_60m_0.30pct | 3515 | 48.8 | 49.1 | $-1896.53 | -5.4% | $-896.53 | -3.2 | done | losing for real |
| momentum_15m_0.10pct | 4214 | 49.6 | 50.3 | $-2187.73 | -5.2% | $-1187.73 | -3.4 | done | losing for real |
| trend_filter | 2502 | 48.4 | 50.2 | $-2196.08 | -8.8% | $-1196.08 | -4.5 | done | losing for real |
| coinflip | 6274 | 50.2 | 49.9 | $-2386.24 | -3.8% | $-1386.24 | -3.0 | done | losing for real |
| always_up | 6274 | 48.5 | 49.0 | $-3513.84 | -5.6% | $-2513.84 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6274 | 50.2 | 51.2 | $-3778.72 | -6.0% | $-2778.72 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12477 | 48.1 | 48.4 | $-6179.50 |
| ETH | 13547 | 48.0 | 47.4 | $-5980.63 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
