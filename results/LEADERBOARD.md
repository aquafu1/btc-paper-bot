# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1760 windows, 40663 settled trades, 345 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 891 | 33.8 | 35.2 | $-768.87 | -8.6% | $231.13 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3962 | 50.7 | 49.8 | $-1078.07 | -2.7% | $-78.07 | -1.7 | done | can't tell from luck |
| value_ev10 | 2087 | 38.0 | 39.0 | $-1292.00 | -6.2% | $-292.00 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3286 | 51.1 | 50.9 | $-1430.48 | -4.4% | $-430.48 | -2.5 | done | losing for real |
| value_ev5 | 3103 | 40.1 | 40.9 | $-1785.53 | -5.8% | $-785.53 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3286 | 48.9 | 49.2 | $-1805.01 | -5.5% | $-805.01 | -3.1 | done | losing for real |
| trend_filter | 2353 | 48.3 | 50.3 | $-2170.52 | -9.2% | $-1170.52 | -4.6 | done | losing for real |
| coinflip | 5911 | 50.2 | 49.9 | $-2341.20 | -4.0% | $-1341.20 | -3.1 | done | losing for real |
| momentum_15m_0.10pct | 3962 | 49.3 | 50.2 | $-2344.90 | -5.9% | $-1344.90 | -3.8 | done | losing for real |
| always_up | 5911 | 48.4 | 49.0 | $-3585.40 | -6.1% | $-2585.40 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5911 | 50.2 | 51.3 | $-3744.39 | -6.3% | $-2744.39 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11188 | 47.9 | 48.5 | $-6379.85 |
| ETH | 12165 | 47.8 | 47.5 | $-6382.29 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
