# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 5:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1910 windows, 42847 settled trades, 437 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 946 | 33.6 | 35.2 | $-868.40 | -9.2% | $131.60 | -2.2 | done | losing for real |
| reversal_15m_0.10pct | 4168 | 50.4 | 49.7 | $-1220.54 | -2.9% | $-220.54 | -1.9 | done | can't tell from luck |
| value_ev10 | 2207 | 38.4 | 39.1 | $-1238.54 | -5.6% | $-238.54 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3481 | 51.1 | 50.9 | $-1465.71 | -4.2% | $-465.71 | -2.5 | done | losing for real |
| value_ev5 | 3289 | 40.5 | 41.0 | $-1718.62 | -5.2% | $-718.62 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3481 | 48.9 | 49.1 | $-1816.43 | -5.2% | $-816.43 | -3.1 | done | losing for real |
| trend_filter | 2477 | 48.5 | 50.2 | $-2112.36 | -8.5% | $-1112.36 | -4.3 | done | losing for real |
| momentum_15m_0.10pct | 4168 | 49.6 | 50.3 | $-2292.10 | -5.5% | $-1292.10 | -3.6 | done | losing for real |
| coinflip | 6210 | 50.2 | 49.9 | $-2356.12 | -3.8% | $-1356.12 | -3.0 | done | losing for real |
| always_up | 6210 | 48.5 | 49.0 | $-3607.84 | -5.8% | $-2607.84 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6210 | 50.2 | 51.2 | $-3732.08 | -6.0% | $-2732.08 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12240 | 48.1 | 48.5 | $-6472.66 |
| ETH | 13297 | 47.9 | 47.4 | $-6371.84 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
