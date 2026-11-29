# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 5:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1815 windows, 41455 settled trades, 435 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 913 | 33.7 | 35.2 | $-787.44 | -8.6% | $212.56 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4042 | 50.8 | 49.8 | $-969.26 | -2.4% | $30.74 | -1.5 | done | can't tell from luck |
| reversal_60m_0.30pct | 3349 | 51.3 | 50.9 | $-1315.78 | -3.9% | $-315.78 | -2.3 | done | losing for real |
| value_ev10 | 2131 | 37.9 | 39.0 | $-1364.76 | -6.4% | $-364.76 | -2.4 | done | losing for real |
| value_ev5 | 3171 | 40.0 | 40.9 | $-1881.38 | -5.9% | $-881.38 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3349 | 48.7 | 49.2 | $-1963.46 | -5.9% | $-963.46 | -3.4 | done | losing for real |
| trend_filter | 2398 | 48.2 | 50.3 | $-2279.10 | -9.5% | $-1279.10 | -4.8 | done | losing for real |
| coinflip | 6020 | 50.2 | 49.8 | $-2347.62 | -3.9% | $-1347.62 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4042 | 49.2 | 50.2 | $-2504.48 | -6.2% | $-1504.48 | -4.0 | done | losing for real |
| always_up | 6020 | 48.3 | 49.0 | $-3677.30 | -6.1% | $-2677.30 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6020 | 50.0 | 51.2 | $-3914.33 | -6.5% | $-2914.33 | -5.2 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11583 | 47.8 | 48.4 | $-6794.80 |
| ETH | 12562 | 47.8 | 47.4 | $-6625.88 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
