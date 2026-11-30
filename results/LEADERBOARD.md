# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 11:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1887 windows, 42478 settled trades, 390 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 933 | 33.7 | 35.2 | $-836.52 | -9.0% | $163.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4137 | 50.5 | 49.7 | $-1167.50 | -2.8% | $-167.50 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3441 | 51.4 | 50.9 | $-1269.42 | -3.7% | $-269.42 | -2.2 | done | losing for real |
| value_ev10 | 2181 | 38.2 | 39.0 | $-1296.15 | -5.9% | $-296.15 | -2.3 | done | losing for real |
| value_ev5 | 3257 | 40.3 | 41.0 | $-1815.73 | -5.6% | $-815.73 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3441 | 48.6 | 49.1 | $-2012.01 | -5.8% | $-1012.01 | -3.4 | done | losing for real |
| trend_filter | 2456 | 48.3 | 50.2 | $-2231.19 | -9.1% | $-1231.19 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4137 | 49.5 | 50.3 | $-2337.28 | -5.6% | $-1337.28 | -3.7 | done | losing for real |
| coinflip | 6165 | 50.2 | 49.9 | $-2389.02 | -3.9% | $-1389.02 | -3.0 | done | losing for real |
| always_up | 6165 | 48.5 | 49.0 | $-3572.12 | -5.8% | $-2572.12 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6165 | 50.2 | 51.2 | $-3777.03 | -6.1% | $-2777.03 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12064 | 48.0 | 48.5 | $-6728.27 |
| ETH | 13104 | 47.9 | 47.4 | $-6391.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
