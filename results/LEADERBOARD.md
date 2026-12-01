# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 2:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1945 windows, 43392 settled trades, 391 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 977 | 34.5 | 35.2 | $-639.69 | -6.5% | $360.31 | -1.5 | done | can't tell from luck |
| value_ev10 | 2249 | 38.9 | 39.0 | $-924.07 | -4.1% | $75.93 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4218 | 50.4 | 49.7 | $-1256.97 | -3.0% | $-256.97 | -1.9 | done | can't tell from luck |
| value_ev5 | 3343 | 40.7 | 41.0 | $-1438.35 | -4.3% | $-438.35 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3519 | 51.1 | 50.9 | $-1466.43 | -4.2% | $-466.43 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3519 | 48.9 | 49.1 | $-1867.70 | -5.3% | $-867.70 | -3.1 | done | losing for real |
| trend_filter | 2506 | 48.4 | 50.2 | $-2195.33 | -8.8% | $-1195.33 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4218 | 49.6 | 50.3 | $-2202.87 | -5.2% | $-1202.87 | -3.4 | done | losing for real |
| coinflip | 6281 | 50.2 | 49.9 | $-2390.64 | -3.8% | $-1390.64 | -3.0 | done | losing for real |
| always_up | 6281 | 48.5 | 49.0 | $-3493.38 | -5.6% | $-2493.38 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6281 | 50.2 | 51.2 | $-3807.97 | -6.1% | $-2807.97 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12513 | 48.1 | 48.4 | $-6192.94 |
| ETH | 13569 | 48.0 | 47.4 | $-5906.23 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
