# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1763 windows, 40692 settled trades, 375 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 892 | 33.9 | 35.2 | $-743.18 | -8.3% | $256.82 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3964 | 50.7 | 49.8 | $-1062.38 | -2.7% | $-62.38 | -1.7 | done | can't tell from luck |
| value_ev10 | 2089 | 38.1 | 39.0 | $-1253.19 | -6.0% | $-253.19 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3288 | 51.1 | 50.9 | $-1414.79 | -4.3% | $-414.79 | -2.5 | done | losing for real |
| value_ev5 | 3105 | 40.2 | 40.9 | $-1746.72 | -5.6% | $-746.72 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3288 | 48.9 | 49.2 | $-1801.89 | -5.5% | $-801.89 | -3.1 | done | losing for real |
| trend_filter | 2354 | 48.3 | 50.3 | $-2180.52 | -9.3% | $-1180.52 | -4.6 | done | losing for real |
| coinflip | 5916 | 50.2 | 49.9 | $-2293.14 | -3.9% | $-1293.14 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3964 | 49.3 | 50.2 | $-2341.78 | -5.9% | $-1341.78 | -3.8 | done | losing for real |
| always_up | 5916 | 48.3 | 49.0 | $-3599.71 | -6.1% | $-2599.71 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5916 | 50.1 | 51.3 | $-3794.39 | -6.4% | $-2794.39 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11205 | 47.9 | 48.5 | $-6278.90 |
| ETH | 12177 | 47.8 | 47.5 | $-6368.58 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
