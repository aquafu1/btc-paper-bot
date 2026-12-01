# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 5:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1959 windows, 43579 settled trades, 360 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 986 | 34.7 | 35.3 | $-616.74 | -6.3% | $383.26 | -1.5 | done | can't tell from luck |
| value_ev10 | 2265 | 38.9 | 39.0 | $-901.35 | -4.0% | $98.65 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4233 | 50.4 | 49.7 | $-1220.56 | -2.9% | $-220.56 | -1.9 | done | can't tell from luck |
| value_ev5 | 3363 | 40.8 | 41.0 | $-1435.32 | -4.3% | $-435.32 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3530 | 51.1 | 50.9 | $-1477.90 | -4.2% | $-477.90 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3530 | 48.9 | 49.1 | $-1857.99 | -5.3% | $-857.99 | -3.1 | done | losing for real |
| trend_filter | 2515 | 48.5 | 50.2 | $-2170.21 | -8.6% | $-1170.21 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4233 | 49.6 | 50.3 | $-2230.21 | -5.3% | $-1230.21 | -3.5 | done | losing for real |
| coinflip | 6308 | 50.2 | 49.9 | $-2378.20 | -3.8% | $-1378.20 | -3.0 | done | losing for real |
| always_up | 6308 | 48.6 | 49.0 | $-3411.13 | -5.4% | $-2411.13 | -4.2 | done | losing for real |
| momentum_5m_0.00pct | 6308 | 50.2 | 51.2 | $-3795.51 | -6.0% | $-2795.51 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12599 | 48.2 | 48.4 | $-6097.97 |
| ETH | 13670 | 48.1 | 47.4 | $-5812.92 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
