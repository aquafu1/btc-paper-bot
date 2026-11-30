# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1826 windows, 41631 settled trades, 434 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4059 | 50.7 | 49.7 | $-1054.79 | -2.6% | $-54.79 | -1.6 | done | can't tell from luck |
| value_ev10 | 2141 | 38.1 | 38.9 | $-1287.13 | -6.0% | $-287.13 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3366 | 51.3 | 50.9 | $-1334.73 | -4.0% | $-334.73 | -2.3 | done | losing for real |
| value_ev5 | 3183 | 40.1 | 40.9 | $-1808.40 | -5.7% | $-808.40 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3366 | 48.7 | 49.1 | $-1916.95 | -5.7% | $-916.95 | -3.3 | done | losing for real |
| trend_filter | 2414 | 48.3 | 50.2 | $-2204.49 | -9.1% | $-1204.49 | -4.6 | done | losing for real |
| coinflip | 6042 | 50.2 | 49.8 | $-2294.46 | -3.8% | $-1294.46 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4059 | 49.3 | 50.2 | $-2414.92 | -5.9% | $-1414.92 | -3.8 | done | losing for real |
| always_up | 6042 | 48.4 | 49.0 | $-3572.99 | -5.9% | $-2572.99 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6042 | 50.1 | 51.2 | $-3818.59 | -6.3% | $-2818.59 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11662 | 47.9 | 48.4 | $-6572.93 |
| ETH | 12659 | 47.8 | 47.4 | $-6345.56 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
