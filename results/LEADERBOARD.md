# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 8:00 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1680 windows, 39698 settled trades, 338 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 848 | 34.2 | 35.2 | $-674.92 | -8.0% | $325.08 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 3896 | 50.8 | 49.9 | $-991.81 | -2.5% | $8.19 | -1.6 | done | can't tell from luck |
| value_ev10 | 2004 | 38.4 | 39.0 | $-1097.63 | -5.5% | $-97.63 | -2.0 | done | losing for real |
| reversal_60m_0.30pct | 3249 | 51.1 | 50.9 | $-1416.87 | -4.4% | $-416.87 | -2.5 | done | losing for real |
| value_ev5 | 2990 | 40.3 | 41.0 | $-1602.76 | -5.4% | $-602.76 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3249 | 48.9 | 49.3 | $-1831.92 | -5.6% | $-831.92 | -3.2 | done | losing for real |
| trend_filter | 2316 | 48.3 | 50.3 | $-2131.37 | -9.2% | $-1131.37 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 3896 | 49.2 | 50.2 | $-2398.99 | -6.2% | $-1398.99 | -3.9 | done | losing for real |
| coinflip | 5750 | 49.9 | 49.9 | $-2516.63 | -4.4% | $-1516.63 | -3.3 | done | losing for real |
| momentum_5m_0.00pct | 5750 | 50.1 | 51.3 | $-3623.05 | -6.3% | $-2623.05 | -4.9 | done | losing for real |
| always_up | 5750 | 48.2 | 49.0 | $-3624.54 | -6.3% | $-2624.54 | -4.7 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10743 | 47.9 | 48.5 | $-6040.80 |
| ETH | 11645 | 47.8 | 47.6 | $-6285.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
