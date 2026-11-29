# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 5:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1814 windows, 41437 settled trades, 439 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 913 | 33.7 | 35.2 | $-787.44 | -8.6% | $212.56 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4040 | 50.8 | 49.8 | $-978.39 | -2.4% | $21.61 | -1.5 | done | can't tell from luck |
| reversal_60m_0.30pct | 3347 | 51.3 | 50.9 | $-1324.91 | -4.0% | $-324.91 | -2.3 | done | losing for real |
| value_ev10 | 2130 | 37.9 | 39.0 | $-1354.76 | -6.4% | $-354.76 | -2.4 | done | losing for real |
| value_ev5 | 3170 | 40.0 | 40.9 | $-1871.38 | -5.9% | $-871.38 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3347 | 48.7 | 49.2 | $-1943.46 | -5.8% | $-943.46 | -3.3 | done | losing for real |
| trend_filter | 2396 | 48.2 | 50.3 | $-2259.10 | -9.4% | $-1259.10 | -4.7 | done | losing for real |
| coinflip | 6018 | 50.2 | 49.8 | $-2356.75 | -3.9% | $-1356.75 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4040 | 49.2 | 50.3 | $-2484.48 | -6.1% | $-1484.48 | -3.9 | done | losing for real |
| always_up | 6018 | 48.3 | 49.0 | $-3686.43 | -6.1% | $-2686.43 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6018 | 50.1 | 51.2 | $-3894.33 | -6.5% | $-2894.33 | -5.2 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11575 | 47.8 | 48.4 | $-6772.68 |
| ETH | 12552 | 47.8 | 47.4 | $-6584.51 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
