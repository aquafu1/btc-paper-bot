# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 1:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1941 windows, 43317 settled trades, 396 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 971 | 34.3 | 35.3 | $-710.18 | -7.3% | $289.82 | -1.7 | done | can't tell from luck |
| value_ev10 | 2241 | 38.7 | 39.0 | $-1021.69 | -4.6% | $-21.69 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 4212 | 50.4 | 49.7 | $-1247.48 | -3.0% | $-247.48 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3515 | 51.2 | 50.9 | $-1442.25 | -4.1% | $-442.25 | -2.5 | done | losing for real |
| value_ev5 | 3334 | 40.7 | 41.0 | $-1525.96 | -4.6% | $-525.96 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3515 | 48.8 | 49.1 | $-1896.53 | -5.4% | $-896.53 | -3.2 | done | losing for real |
| trend_filter | 2501 | 48.4 | 50.2 | $-2221.76 | -8.9% | $-1221.76 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4212 | 49.6 | 50.3 | $-2248.52 | -5.3% | $-1248.52 | -3.5 | done | losing for real |
| coinflip | 6272 | 50.2 | 49.9 | $-2366.24 | -3.8% | $-1366.24 | -3.0 | done | losing for real |
| always_up | 6272 | 48.5 | 49.0 | $-3574.63 | -5.7% | $-2574.63 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6272 | 50.2 | 51.2 | $-3839.51 | -6.1% | $-2839.51 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12468 | 48.1 | 48.4 | $-6339.30 |
| ETH | 13539 | 48.0 | 47.4 | $-6171.23 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
