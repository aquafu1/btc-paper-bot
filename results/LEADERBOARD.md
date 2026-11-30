# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1825 windows, 41624 settled trades, 438 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4059 | 50.7 | 49.7 | $-1054.79 | -2.6% | $-54.79 | -1.6 | done | can't tell from luck |
| value_ev10 | 2141 | 38.1 | 38.9 | $-1287.13 | -6.0% | $-287.13 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3365 | 51.3 | 50.9 | $-1343.50 | -4.0% | $-343.50 | -2.4 | done | losing for real |
| value_ev5 | 3182 | 40.1 | 40.9 | $-1798.40 | -5.7% | $-798.40 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3365 | 48.7 | 49.1 | $-1906.95 | -5.7% | $-906.95 | -3.3 | done | losing for real |
| trend_filter | 2413 | 48.3 | 50.2 | $-2194.49 | -9.1% | $-1194.49 | -4.6 | done | losing for real |
| coinflip | 6041 | 50.2 | 49.8 | $-2303.23 | -3.8% | $-1303.23 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4059 | 49.3 | 50.2 | $-2414.92 | -5.9% | $-1414.92 | -3.8 | done | losing for real |
| always_up | 6041 | 48.4 | 49.0 | $-3581.76 | -5.9% | $-2581.76 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6041 | 50.1 | 51.2 | $-3808.59 | -6.3% | $-2808.59 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11655 | 47.9 | 48.4 | $-6559.23 |
| ETH | 12659 | 47.8 | 47.4 | $-6345.56 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
