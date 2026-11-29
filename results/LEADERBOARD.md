# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 1:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1799 windows, 41222 settled trades, 367 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 906 | 33.7 | 35.2 | $-801.57 | -8.8% | $198.43 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4018 | 50.7 | 49.8 | $-1060.37 | -2.6% | $-60.37 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3331 | 51.4 | 50.9 | $-1270.49 | -3.8% | $-270.49 | -2.2 | done | losing for real |
| value_ev10 | 2119 | 37.9 | 39.0 | $-1368.71 | -6.5% | $-368.71 | -2.4 | done | losing for real |
| value_ev5 | 3153 | 40.0 | 41.0 | $-1910.76 | -6.1% | $-910.76 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3331 | 48.6 | 49.2 | $-1995.62 | -6.0% | $-995.62 | -3.4 | done | losing for real |
| trend_filter | 2379 | 48.1 | 50.2 | $-2272.51 | -9.6% | $-1272.51 | -4.8 | done | losing for real |
| coinflip | 5989 | 50.2 | 49.8 | $-2304.51 | -3.8% | $-1304.51 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4018 | 49.3 | 50.2 | $-2403.30 | -6.0% | $-1403.30 | -3.8 | done | losing for real |
| always_up | 5989 | 48.4 | 49.0 | $-3580.69 | -6.0% | $-2580.69 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5989 | 50.1 | 51.2 | $-3787.74 | -6.3% | $-2787.74 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11471 | 47.8 | 48.4 | $-6673.66 |
| ETH | 12441 | 47.8 | 47.4 | $-6498.38 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
