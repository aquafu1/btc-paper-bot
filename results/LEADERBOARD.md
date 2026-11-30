# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 10:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1834 windows, 41745 settled trades, 397 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4071 | 50.7 | 49.7 | $-1073.71 | -2.6% | $-73.71 | -1.7 | done | can't tell from luck |
| value_ev10 | 2146 | 38.2 | 39.0 | $-1256.40 | -5.9% | $-256.40 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3376 | 51.2 | 50.9 | $-1356.65 | -4.0% | $-356.65 | -2.4 | done | losing for real |
| value_ev5 | 3194 | 40.2 | 40.9 | $-1796.06 | -5.6% | $-796.06 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3376 | 48.8 | 49.1 | $-1893.83 | -5.6% | $-893.83 | -3.2 | done | losing for real |
| trend_filter | 2417 | 48.3 | 50.2 | $-2215.18 | -9.2% | $-1215.18 | -4.6 | done | losing for real |
| coinflip | 6059 | 50.2 | 49.8 | $-2369.82 | -3.9% | $-1369.82 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4071 | 49.3 | 50.3 | $-2409.36 | -5.9% | $-1409.36 | -3.8 | done | losing for real |
| always_up | 6059 | 48.5 | 49.0 | $-3515.97 | -5.8% | $-2515.97 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6059 | 50.1 | 51.2 | $-3822.11 | -6.3% | $-2822.11 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11719 | 47.9 | 48.4 | $-6572.08 |
| ETH | 12716 | 47.9 | 47.4 | $-6348.05 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
