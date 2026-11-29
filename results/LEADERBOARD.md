# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1778 windows, 40921 settled trades, 383 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 897 | 33.9 | 35.2 | $-736.42 | -8.2% | $263.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3986 | 50.7 | 49.8 | $-1061.98 | -2.7% | $-61.98 | -1.7 | done | can't tell from luck |
| value_ev10 | 2102 | 38.1 | 39.0 | $-1267.78 | -6.0% | $-267.78 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3309 | 51.2 | 50.9 | $-1353.65 | -4.1% | $-353.65 | -2.4 | done | losing for real |
| value_ev5 | 3126 | 40.1 | 40.9 | $-1776.91 | -5.7% | $-776.91 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3309 | 48.8 | 49.2 | $-1876.27 | -5.7% | $-876.27 | -3.2 | done | losing for real |
| trend_filter | 2365 | 48.2 | 50.3 | $-2207.73 | -9.3% | $-1207.73 | -4.7 | done | losing for real |
| coinflip | 5947 | 50.2 | 49.9 | $-2278.26 | -3.8% | $-1278.26 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3986 | 49.3 | 50.3 | $-2346.03 | -5.9% | $-1346.03 | -3.8 | done | losing for real |
| always_up | 5947 | 48.4 | 49.0 | $-3596.10 | -6.0% | $-2596.10 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5947 | 50.1 | 51.3 | $-3792.26 | -6.4% | $-2792.26 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11313 | 47.9 | 48.5 | $-6350.80 |
| ETH | 12298 | 47.8 | 47.5 | $-6358.36 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
