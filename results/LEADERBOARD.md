# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 1:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1796 windows, 41176 settled trades, 371 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 906 | 33.7 | 35.2 | $-801.57 | -8.8% | $198.43 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4016 | 50.7 | 49.8 | $-1061.98 | -2.6% | $-61.98 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3324 | 51.3 | 50.9 | $-1313.86 | -4.0% | $-313.86 | -2.3 | done | losing for real |
| value_ev10 | 2117 | 37.9 | 39.0 | $-1371.31 | -6.5% | $-371.31 | -2.4 | done | losing for real |
| value_ev5 | 3150 | 40.0 | 40.9 | $-1903.36 | -6.0% | $-903.36 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3324 | 48.7 | 49.2 | $-1948.22 | -5.9% | $-948.22 | -3.4 | done | losing for real |
| trend_filter | 2377 | 48.1 | 50.2 | $-2275.11 | -9.6% | $-1275.11 | -4.8 | done | losing for real |
| coinflip | 5982 | 50.2 | 49.8 | $-2313.14 | -3.9% | $-1313.14 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4016 | 49.3 | 50.2 | $-2402.43 | -6.0% | $-1402.43 | -3.8 | done | losing for real |
| always_up | 5982 | 48.4 | 49.0 | $-3554.90 | -5.9% | $-2554.90 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5982 | 50.1 | 51.2 | $-3832.10 | -6.4% | $-2832.10 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11445 | 47.8 | 48.4 | $-6629.95 |
| ETH | 12421 | 47.8 | 47.4 | $-6563.79 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
