# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 9:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1973 windows, 43781 settled trades, 400 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 993 | 34.6 | 35.3 | $-636.27 | -6.4% | $363.73 | -1.5 | done | can't tell from luck |
| value_ev10 | 2279 | 39.0 | 39.0 | $-876.75 | -3.8% | $123.25 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4253 | 50.4 | 49.7 | $-1239.60 | -2.9% | $-239.60 | -1.9 | done | can't tell from luck |
| value_ev5 | 3381 | 40.8 | 41.0 | $-1410.79 | -4.2% | $-410.79 | -2.0 | done | losing for real |
| reversal_60m_0.30pct | 3543 | 51.1 | 50.9 | $-1487.20 | -4.2% | $-487.20 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3543 | 48.9 | 49.1 | $-1849.20 | -5.2% | $-849.20 | -3.1 | done | losing for real |
| trend_filter | 2525 | 48.5 | 50.2 | $-2160.72 | -8.6% | $-1160.72 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4253 | 49.6 | 50.2 | $-2230.80 | -5.2% | $-1230.80 | -3.4 | done | losing for real |
| coinflip | 6337 | 50.2 | 49.9 | $-2366.70 | -3.7% | $-1366.70 | -3.0 | done | losing for real |
| always_up | 6337 | 48.5 | 49.0 | $-3504.70 | -5.5% | $-2504.70 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6337 | 50.1 | 51.2 | $-3830.66 | -6.0% | $-2830.66 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12694 | 48.2 | 48.4 | $-6110.37 |
| ETH | 13777 | 48.0 | 47.4 | $-5898.80 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
