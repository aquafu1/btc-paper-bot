# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 9:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1735 windows, 40347 settled trades, 336 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 877 | 33.6 | 35.2 | $-795.97 | -9.1% | $204.03 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 3938 | 50.7 | 49.9 | $-1060.11 | -2.7% | $-60.11 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3270 | 51.2 | 50.9 | $-1404.56 | -4.3% | $-404.56 | -2.5 | done | losing for real |
| value_ev10 | 2062 | 37.8 | 39.0 | $-1417.74 | -6.9% | $-417.74 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3270 | 48.8 | 49.2 | $-1853.54 | -5.7% | $-853.54 | -3.2 | done | losing for real |
| value_ev5 | 3068 | 39.9 | 40.9 | $-1959.10 | -6.4% | $-959.10 | -3.0 | done | losing for real |
| trend_filter | 2344 | 48.3 | 50.3 | $-2178.24 | -9.3% | $-1178.24 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3938 | 49.3 | 50.2 | $-2363.02 | -6.0% | $-1363.02 | -3.8 | done | losing for real |
| coinflip | 5860 | 50.1 | 49.8 | $-2385.66 | -4.1% | $-1385.66 | -3.1 | done | losing for real |
| always_up | 5860 | 48.3 | 49.0 | $-3607.68 | -6.2% | $-2607.68 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5860 | 50.2 | 51.3 | $-3619.59 | -6.2% | $-2619.59 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11046 | 47.9 | 48.5 | $-6490.62 |
| ETH | 11991 | 47.7 | 47.5 | $-6570.36 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
