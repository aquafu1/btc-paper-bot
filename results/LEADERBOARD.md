# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 7:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1822 windows, 41573 settled trades, 451 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4052 | 50.7 | 49.8 | $-1052.66 | -2.6% | $-52.66 | -1.6 | done | can't tell from luck |
| value_ev10 | 2139 | 38.0 | 38.9 | $-1309.09 | -6.1% | $-309.09 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3361 | 51.2 | 50.9 | $-1391.61 | -4.1% | $-391.61 | -2.4 | done | losing for real |
| value_ev5 | 3179 | 40.1 | 40.9 | $-1825.70 | -5.7% | $-825.70 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3361 | 48.8 | 49.1 | $-1866.95 | -5.6% | $-866.95 | -3.2 | done | losing for real |
| trend_filter | 2410 | 48.4 | 50.2 | $-2164.49 | -9.0% | $-1164.49 | -4.5 | done | losing for real |
| coinflip | 6034 | 50.2 | 49.8 | $-2326.27 | -3.9% | $-1326.27 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4052 | 49.3 | 50.2 | $-2412.05 | -6.0% | $-1412.05 | -3.8 | done | losing for real |
| always_up | 6034 | 48.4 | 49.0 | $-3558.86 | -5.9% | $-2558.86 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6034 | 50.1 | 51.2 | $-3795.89 | -6.3% | $-2795.89 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11636 | 47.9 | 48.4 | $-6525.64 |
| ETH | 12627 | 47.8 | 47.4 | $-6388.96 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
