# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1777 windows, 40900 settled trades, 397 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 897 | 33.9 | 35.2 | $-736.42 | -8.2% | $263.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3985 | 50.6 | 49.8 | $-1070.40 | -2.7% | $-70.40 | -1.7 | done | can't tell from luck |
| value_ev10 | 2101 | 38.1 | 39.0 | $-1257.78 | -6.0% | $-257.78 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3306 | 51.1 | 50.9 | $-1377.95 | -4.2% | $-377.95 | -2.4 | done | losing for real |
| value_ev5 | 3124 | 40.1 | 40.9 | $-1756.91 | -5.6% | $-756.91 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3306 | 48.9 | 49.2 | $-1846.27 | -5.6% | $-846.27 | -3.2 | done | losing for real |
| trend_filter | 2364 | 48.3 | 50.3 | $-2197.73 | -9.3% | $-1197.73 | -4.6 | done | losing for real |
| coinflip | 5944 | 50.2 | 49.9 | $-2248.26 | -3.8% | $-1248.26 | -2.9 | done | losing for real |
| momentum_15m_0.10pct | 3985 | 49.4 | 50.3 | $-2336.03 | -5.9% | $-1336.03 | -3.7 | done | losing for real |
| always_up | 5944 | 48.4 | 49.0 | $-3566.10 | -6.0% | $-2566.10 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5944 | 50.1 | 51.3 | $-3798.13 | -6.4% | $-2798.13 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11305 | 47.9 | 48.5 | $-6307.65 |
| ETH | 12285 | 47.8 | 47.5 | $-6300.11 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
