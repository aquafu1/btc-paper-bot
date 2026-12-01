# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 6:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1915 windows, 42937 settled trades, 439 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 947 | 33.7 | 35.3 | $-859.96 | -9.1% | $140.04 | -2.1 | done | losing for real |
| value_ev10 | 2210 | 38.5 | 39.1 | $-1208.97 | -5.5% | $-208.97 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4178 | 50.5 | 49.7 | $-1214.22 | -2.9% | $-214.22 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3491 | 51.2 | 50.9 | $-1439.87 | -4.1% | $-439.87 | -2.5 | done | losing for real |
| value_ev5 | 3297 | 40.5 | 41.0 | $-1696.02 | -5.1% | $-696.02 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3491 | 48.8 | 49.1 | $-1860.77 | -5.3% | $-860.77 | -3.1 | done | losing for real |
| trend_filter | 2482 | 48.4 | 50.2 | $-2162.36 | -8.7% | $-1162.36 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4178 | 49.5 | 50.3 | $-2314.51 | -5.5% | $-1314.51 | -3.6 | done | losing for real |
| coinflip | 6221 | 50.2 | 49.9 | $-2361.14 | -3.8% | $-1361.14 | -3.0 | done | losing for real |
| always_up | 6221 | 48.4 | 49.0 | $-3664.47 | -5.9% | $-2664.47 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6221 | 50.2 | 51.2 | $-3805.10 | -6.1% | $-2805.10 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12276 | 48.1 | 48.5 | $-6582.67 |
| ETH | 13351 | 47.9 | 47.5 | $-6420.50 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
