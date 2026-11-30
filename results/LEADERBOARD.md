# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 3:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1903 windows, 42723 settled trades, 423 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 942 | 33.7 | 35.2 | $-848.30 | -9.0% | $151.70 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4157 | 50.4 | 49.7 | $-1228.09 | -3.0% | $-228.09 | -1.9 | done | can't tell from luck |
| value_ev10 | 2197 | 38.3 | 39.0 | $-1270.33 | -5.8% | $-270.33 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3468 | 51.2 | 50.9 | $-1404.33 | -4.0% | $-404.33 | -2.4 | done | losing for real |
| value_ev5 | 3278 | 40.4 | 41.0 | $-1761.12 | -5.4% | $-761.12 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3468 | 48.8 | 49.1 | $-1885.36 | -5.4% | $-885.36 | -3.2 | done | losing for real |
| trend_filter | 2468 | 48.4 | 50.2 | $-2175.89 | -8.8% | $-1175.89 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4157 | 49.6 | 50.3 | $-2295.41 | -5.5% | $-1295.41 | -3.6 | done | losing for real |
| coinflip | 6196 | 50.2 | 49.9 | $-2350.51 | -3.8% | $-1350.51 | -3.0 | done | losing for real |
| always_up | 6196 | 48.4 | 49.0 | $-3687.48 | -6.0% | $-2687.48 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6196 | 50.2 | 51.2 | $-3807.95 | -6.1% | $-2807.95 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12181 | 48.0 | 48.5 | $-6694.10 |
| ETH | 13232 | 47.9 | 47.4 | $-6436.44 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
