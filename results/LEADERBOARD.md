# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 6:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1768 windows, 40774 settled trades, 403 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 894 | 33.8 | 35.2 | $-763.18 | -8.5% | $236.82 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3972 | 50.6 | 49.8 | $-1123.60 | -2.8% | $-123.60 | -1.8 | done | can't tell from luck |
| value_ev10 | 2095 | 38.0 | 39.0 | $-1313.19 | -6.3% | $-313.19 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3296 | 51.1 | 50.9 | $-1434.42 | -4.4% | $-434.42 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3296 | 48.9 | 49.2 | $-1808.49 | -5.5% | $-808.49 | -3.1 | done | losing for real |
| value_ev5 | 3112 | 40.1 | 40.9 | $-1816.72 | -5.8% | $-816.72 | -2.8 | done | losing for real |
| trend_filter | 2359 | 48.3 | 50.3 | $-2172.46 | -9.2% | $-1172.46 | -4.6 | done | losing for real |
| coinflip | 5926 | 50.2 | 49.9 | $-2279.57 | -3.8% | $-1279.57 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3972 | 49.4 | 50.3 | $-2304.70 | -5.8% | $-1304.70 | -3.7 | done | losing for real |
| always_up | 5926 | 48.4 | 49.0 | $-3553.70 | -6.0% | $-2553.70 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5926 | 50.1 | 51.3 | $-3789.20 | -6.4% | $-2789.20 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11243 | 47.9 | 48.5 | $-6325.49 |
| ETH | 12221 | 47.8 | 47.5 | $-6449.52 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
