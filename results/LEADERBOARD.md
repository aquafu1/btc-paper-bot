# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 10:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1882 windows, 42410 settled trades, 411 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 933 | 33.7 | 35.2 | $-836.52 | -9.0% | $163.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4128 | 50.5 | 49.7 | $-1172.35 | -2.8% | $-172.35 | -1.8 | done | can't tell from luck |
| value_ev10 | 2181 | 38.2 | 39.0 | $-1296.15 | -5.9% | $-296.15 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3436 | 51.3 | 50.9 | $-1297.43 | -3.8% | $-297.43 | -2.3 | done | losing for real |
| value_ev5 | 3254 | 40.3 | 41.0 | $-1807.83 | -5.6% | $-807.83 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3436 | 48.7 | 49.1 | $-1980.79 | -5.8% | $-980.79 | -3.4 | done | losing for real |
| trend_filter | 2452 | 48.4 | 50.2 | $-2191.19 | -8.9% | $-1191.19 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4128 | 49.5 | 50.3 | $-2339.74 | -5.7% | $-1339.74 | -3.7 | done | losing for real |
| coinflip | 6154 | 50.2 | 49.9 | $-2429.43 | -3.9% | $-1429.43 | -3.1 | done | losing for real |
| always_up | 6154 | 48.5 | 49.0 | $-3566.34 | -5.8% | $-2566.34 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6154 | 50.2 | 51.2 | $-3759.49 | -6.1% | $-2759.49 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12032 | 48.0 | 48.5 | $-6683.59 |
| ETH | 13068 | 47.9 | 47.4 | $-6409.44 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
