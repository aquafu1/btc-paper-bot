# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 11:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1790 windows, 41077 settled trades, 382 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 901 | 33.7 | 35.2 | $-776.42 | -8.6% | $223.58 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4006 | 50.7 | 49.8 | $-1024.05 | -2.6% | $-24.05 | -1.6 | done | can't tell from luck |
| value_ev10 | 2110 | 38.0 | 39.0 | $-1326.16 | -6.3% | $-326.16 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3316 | 51.2 | 50.9 | $-1371.42 | -4.1% | $-371.42 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3316 | 48.8 | 49.2 | $-1868.22 | -5.6% | $-868.22 | -3.2 | done | losing for real |
| value_ev5 | 3140 | 40.0 | 41.0 | $-1895.30 | -6.0% | $-895.30 | -2.9 | done | losing for real |
| trend_filter | 2372 | 48.2 | 50.3 | $-2225.11 | -9.4% | $-1225.11 | -4.7 | done | losing for real |
| coinflip | 5970 | 50.2 | 49.9 | $-2307.39 | -3.9% | $-1307.39 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4006 | 49.3 | 50.3 | $-2424.08 | -6.1% | $-1424.08 | -3.9 | done | losing for real |
| always_up | 5970 | 48.4 | 49.0 | $-3597.89 | -6.0% | $-2597.89 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5970 | 50.1 | 51.3 | $-3859.98 | -6.5% | $-2859.98 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11397 | 47.9 | 48.5 | $-6533.09 |
| ETH | 12370 | 47.8 | 47.5 | $-6558.70 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
