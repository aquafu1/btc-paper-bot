# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 7:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1725 windows, 40258 settled trades, 325 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 877 | 33.6 | 35.2 | $-795.97 | -9.1% | $204.03 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 3933 | 50.7 | 49.9 | $-1069.78 | -2.7% | $-69.78 | -1.7 | done | can't tell from luck |
| value_ev10 | 2055 | 37.9 | 39.0 | $-1347.74 | -6.6% | $-347.74 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3270 | 51.2 | 50.9 | $-1404.56 | -4.3% | $-404.56 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3270 | 48.8 | 49.2 | $-1853.54 | -5.7% | $-853.54 | -3.2 | done | losing for real |
| value_ev5 | 3059 | 39.9 | 40.9 | $-1890.83 | -6.2% | $-890.83 | -2.9 | done | losing for real |
| trend_filter | 2341 | 48.3 | 50.3 | $-2186.85 | -9.3% | $-1186.85 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3933 | 49.3 | 50.2 | $-2353.46 | -6.0% | $-1353.46 | -3.8 | done | losing for real |
| coinflip | 5840 | 50.1 | 49.8 | $-2399.04 | -4.1% | $-1399.04 | -3.1 | done | losing for real |
| always_up | 5840 | 48.3 | 49.0 | $-3632.51 | -6.2% | $-2632.51 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5840 | 50.2 | 51.3 | $-3640.72 | -6.2% | $-2640.72 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11009 | 47.9 | 48.5 | $-6471.76 |
| ETH | 11939 | 47.8 | 47.5 | $-6519.00 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
