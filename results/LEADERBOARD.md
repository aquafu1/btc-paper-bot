# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1811 windows, 41397 settled trades, 421 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 913 | 33.7 | 35.2 | $-787.44 | -8.6% | $212.56 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4034 | 50.7 | 49.8 | $-1033.19 | -2.6% | $-33.19 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3345 | 51.3 | 50.9 | $-1304.91 | -3.9% | $-304.91 | -2.3 | done | losing for real |
| value_ev10 | 2129 | 38.0 | 39.0 | $-1344.76 | -6.3% | $-344.76 | -2.4 | done | losing for real |
| value_ev5 | 3167 | 40.0 | 40.9 | $-1880.01 | -5.9% | $-880.01 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3345 | 48.7 | 49.2 | $-1960.55 | -5.9% | $-960.55 | -3.4 | done | losing for real |
| trend_filter | 2394 | 48.2 | 50.3 | $-2276.19 | -9.5% | $-1276.19 | -4.8 | done | losing for real |
| coinflip | 6012 | 50.2 | 49.8 | $-2332.99 | -3.9% | $-1332.99 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4034 | 49.3 | 50.3 | $-2424.48 | -6.0% | $-1424.48 | -3.9 | done | losing for real |
| always_up | 6012 | 48.3 | 49.0 | $-3665.50 | -6.1% | $-2665.50 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6012 | 50.1 | 51.2 | $-3871.42 | -6.4% | $-2871.42 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11556 | 47.8 | 48.4 | $-6749.58 |
| ETH | 12531 | 47.8 | 47.4 | $-6547.64 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
