# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 6:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1818 windows, 41504 settled trades, 466 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 914 | 33.7 | 35.1 | $-797.44 | -8.7% | $202.56 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4048 | 50.7 | 49.8 | $-1029.26 | -2.5% | $-29.26 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3354 | 51.3 | 50.9 | $-1354.03 | -4.0% | $-354.03 | -2.4 | done | losing for real |
| value_ev10 | 2133 | 37.9 | 38.9 | $-1360.52 | -6.4% | $-360.52 | -2.4 | done | losing for real |
| value_ev5 | 3173 | 40.0 | 40.9 | $-1877.13 | -5.9% | $-877.13 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3354 | 48.7 | 49.1 | $-1929.10 | -5.8% | $-929.10 | -3.3 | done | losing for real |
| trend_filter | 2402 | 48.3 | 50.3 | $-2234.74 | -9.3% | $-1234.74 | -4.7 | done | losing for real |
| coinflip | 6026 | 50.2 | 49.8 | $-2355.26 | -3.9% | $-1355.26 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4048 | 49.3 | 50.3 | $-2456.29 | -6.1% | $-1456.29 | -3.9 | done | losing for real |
| always_up | 6026 | 48.4 | 49.0 | $-3629.10 | -6.0% | $-2629.10 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6026 | 50.1 | 51.2 | $-3866.14 | -6.4% | $-2866.14 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11604 | 47.9 | 48.4 | $-6746.76 |
| ETH | 12590 | 47.8 | 47.4 | $-6558.02 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
