# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 2:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1803 windows, 41271 settled trades, 371 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 907 | 33.6 | 35.2 | $-811.57 | -8.9% | $188.43 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4023 | 50.7 | 49.8 | $-1070.43 | -2.7% | $-70.43 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3334 | 51.3 | 50.9 | $-1280.61 | -3.8% | $-280.61 | -2.3 | done | losing for real |
| value_ev10 | 2122 | 37.9 | 39.0 | $-1379.20 | -6.5% | $-379.20 | -2.4 | done | losing for real |
| value_ev5 | 3157 | 40.0 | 41.0 | $-1908.12 | -6.0% | $-908.12 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3334 | 48.7 | 49.2 | $-1990.58 | -6.0% | $-990.58 | -3.4 | done | losing for real |
| trend_filter | 2383 | 48.1 | 50.2 | $-2277.47 | -9.6% | $-1277.47 | -4.8 | done | losing for real |
| coinflip | 5996 | 50.2 | 49.8 | $-2293.56 | -3.8% | $-1293.56 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4023 | 49.3 | 50.2 | $-2398.76 | -6.0% | $-1398.76 | -3.8 | done | losing for real |
| always_up | 5996 | 48.4 | 49.0 | $-3612.02 | -6.0% | $-2612.02 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5996 | 50.1 | 51.2 | $-3822.70 | -6.4% | $-2822.70 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11492 | 47.8 | 48.4 | $-6711.35 |
| ETH | 12469 | 47.8 | 47.4 | $-6549.44 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
