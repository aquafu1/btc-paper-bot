# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 8:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1971 windows, 43761 settled trades, 375 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 992 | 34.7 | 35.3 | $-626.27 | -6.3% | $373.73 | -1.5 | done | can't tell from luck |
| value_ev10 | 2277 | 39.0 | 39.0 | $-856.75 | -3.8% | $143.25 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4250 | 50.4 | 49.7 | $-1222.56 | -2.9% | $-222.56 | -1.9 | done | can't tell from luck |
| value_ev5 | 3379 | 40.8 | 41.0 | $-1390.79 | -4.1% | $-390.79 | -2.0 | done | losing for real |
| reversal_60m_0.30pct | 3543 | 51.1 | 50.9 | $-1487.20 | -4.2% | $-487.20 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3543 | 48.9 | 49.1 | $-1849.20 | -5.2% | $-849.20 | -3.1 | done | losing for real |
| trend_filter | 2525 | 48.5 | 50.2 | $-2160.72 | -8.6% | $-1160.72 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4250 | 49.6 | 50.2 | $-2236.68 | -5.3% | $-1236.68 | -3.5 | done | losing for real |
| coinflip | 6334 | 50.3 | 49.9 | $-2336.70 | -3.7% | $-1336.70 | -2.9 | done | losing for real |
| always_up | 6334 | 48.5 | 49.0 | $-3510.58 | -5.5% | $-2510.58 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6334 | 50.1 | 51.2 | $-3849.49 | -6.1% | $-2849.49 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12689 | 48.2 | 48.4 | $-6113.68 |
| ETH | 13762 | 48.1 | 47.4 | $-5829.02 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
