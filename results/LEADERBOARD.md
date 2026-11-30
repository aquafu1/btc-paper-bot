# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 12:00 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1840 windows, 41810 settled trades, 368 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 918 | 33.7 | 35.1 | $-805.27 | -8.8% | $194.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4077 | 50.6 | 49.7 | $-1076.98 | -2.6% | $-76.98 | -1.7 | done | can't tell from luck |
| value_ev10 | 2148 | 38.1 | 39.0 | $-1276.40 | -5.9% | $-276.40 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3379 | 51.3 | 50.9 | $-1349.77 | -4.0% | $-349.77 | -2.4 | done | losing for real |
| value_ev5 | 3201 | 40.1 | 40.9 | $-1847.28 | -5.8% | $-847.28 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3379 | 48.7 | 49.1 | $-1906.36 | -5.6% | $-906.36 | -3.3 | done | losing for real |
| trend_filter | 2421 | 48.3 | 50.2 | $-2203.87 | -9.1% | $-1203.87 | -4.6 | done | losing for real |
| coinflip | 6070 | 50.2 | 49.8 | $-2394.49 | -3.9% | $-1394.49 | -3.1 | done | losing for real |
| momentum_15m_0.10pct | 4077 | 49.4 | 50.3 | $-2416.78 | -5.9% | $-1416.78 | -3.8 | done | losing for real |
| always_up | 6070 | 48.5 | 49.0 | $-3525.20 | -5.8% | $-2525.20 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6070 | 50.2 | 51.2 | $-3770.43 | -6.2% | $-2770.43 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11746 | 47.9 | 48.4 | $-6623.16 |
| ETH | 12754 | 47.9 | 47.4 | $-6365.45 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
