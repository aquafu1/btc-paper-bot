# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 5:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1766 windows, 40743 settled trades, 389 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 894 | 33.8 | 35.2 | $-763.18 | -8.5% | $236.82 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3968 | 50.7 | 49.8 | $-1083.60 | -2.7% | $-83.60 | -1.7 | done | can't tell from luck |
| value_ev10 | 2094 | 38.0 | 39.0 | $-1303.19 | -6.2% | $-303.19 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3293 | 51.1 | 50.9 | $-1404.42 | -4.3% | $-404.42 | -2.5 | done | losing for real |
| value_ev5 | 3110 | 40.1 | 40.9 | $-1796.72 | -5.8% | $-796.72 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3293 | 48.9 | 49.2 | $-1834.12 | -5.6% | $-834.12 | -3.2 | done | losing for real |
| trend_filter | 2357 | 48.3 | 50.3 | $-2192.75 | -9.3% | $-1192.75 | -4.6 | done | losing for real |
| coinflip | 5922 | 50.2 | 49.9 | $-2310.53 | -3.9% | $-1310.53 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3968 | 49.3 | 50.2 | $-2335.66 | -5.9% | $-1335.66 | -3.7 | done | losing for real |
| always_up | 5922 | 48.4 | 49.0 | $-3584.66 | -6.1% | $-2584.66 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5922 | 50.1 | 51.3 | $-3789.50 | -6.4% | $-2789.50 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11229 | 47.9 | 48.5 | $-6346.29 |
| ETH | 12204 | 47.8 | 47.5 | $-6467.83 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
