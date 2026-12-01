# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 2:00 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1944 windows, 43368 settled trades, 403 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 975 | 34.4 | 35.2 | $-669.40 | -6.9% | $330.60 | -1.6 | done | can't tell from luck |
| value_ev10 | 2246 | 38.8 | 39.0 | $-969.28 | -4.3% | $30.72 | -1.7 | done | can't tell from luck |
| reversal_15m_0.10pct | 4217 | 50.4 | 49.7 | $-1246.97 | -3.0% | $-246.97 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3517 | 51.2 | 50.9 | $-1446.43 | -4.1% | $-446.43 | -2.5 | done | losing for real |
| value_ev5 | 3340 | 40.7 | 41.0 | $-1483.56 | -4.4% | $-483.56 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3517 | 48.8 | 49.1 | $-1897.41 | -5.4% | $-897.41 | -3.2 | done | losing for real |
| trend_filter | 2505 | 48.4 | 50.2 | $-2185.33 | -8.7% | $-1185.33 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4217 | 49.6 | 50.3 | $-2217.73 | -5.3% | $-1217.73 | -3.4 | done | losing for real |
| coinflip | 6278 | 50.2 | 49.9 | $-2385.49 | -3.8% | $-1385.49 | -3.0 | done | losing for real |
| always_up | 6278 | 48.5 | 49.0 | $-3513.09 | -5.6% | $-2513.09 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6278 | 50.2 | 51.2 | $-3777.97 | -6.0% | $-2777.97 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12497 | 48.1 | 48.4 | $-6233.09 |
| ETH | 13561 | 48.0 | 47.4 | $-5975.33 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
