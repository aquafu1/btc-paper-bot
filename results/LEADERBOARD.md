# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 5:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1956 windows, 43544 settled trades, 371 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 984 | 34.7 | 35.3 | $-620.77 | -6.3% | $379.23 | -1.5 | done | can't tell from luck |
| value_ev10 | 2261 | 38.9 | 39.0 | $-908.49 | -4.0% | $91.51 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4232 | 50.4 | 49.7 | $-1210.56 | -2.9% | $-210.56 | -1.8 | done | can't tell from luck |
| value_ev5 | 3359 | 40.8 | 41.0 | $-1442.46 | -4.3% | $-442.46 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3527 | 51.1 | 50.9 | $-1464.24 | -4.2% | $-464.24 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3527 | 48.9 | 49.1 | $-1875.13 | -5.3% | $-875.13 | -3.1 | done | losing for real |
| trend_filter | 2513 | 48.4 | 50.2 | $-2197.35 | -8.7% | $-1197.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4232 | 49.6 | 50.3 | $-2241.36 | -5.3% | $-1241.36 | -3.5 | done | losing for real |
| coinflip | 6303 | 50.2 | 49.9 | $-2386.66 | -3.8% | $-1386.66 | -3.0 | done | losing for real |
| always_up | 6303 | 48.6 | 49.0 | $-3429.42 | -5.4% | $-2429.42 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6303 | 50.1 | 51.2 | $-3848.24 | -6.1% | $-2848.24 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12579 | 48.2 | 48.4 | $-6149.14 |
| ETH | 13655 | 48.0 | 47.4 | $-5891.32 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
