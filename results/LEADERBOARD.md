# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 10:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1833 windows, 41733 settled trades, 412 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4069 | 50.7 | 49.7 | $-1074.87 | -2.6% | $-74.87 | -1.7 | done | can't tell from luck |
| value_ev10 | 2146 | 38.2 | 39.0 | $-1256.40 | -5.9% | $-256.40 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3376 | 51.2 | 50.9 | $-1356.65 | -4.0% | $-356.65 | -2.4 | done | losing for real |
| value_ev5 | 3193 | 40.2 | 40.9 | $-1786.06 | -5.6% | $-786.06 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3376 | 48.8 | 49.1 | $-1893.83 | -5.6% | $-893.83 | -3.2 | done | losing for real |
| trend_filter | 2416 | 48.3 | 50.2 | $-2224.49 | -9.2% | $-1224.49 | -4.6 | done | losing for real |
| coinflip | 6057 | 50.2 | 49.8 | $-2349.82 | -3.9% | $-1349.82 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4069 | 49.3 | 50.3 | $-2408.68 | -5.9% | $-1408.68 | -3.8 | done | losing for real |
| always_up | 6057 | 48.5 | 49.0 | $-3495.97 | -5.8% | $-2495.97 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6057 | 50.1 | 51.2 | $-3842.59 | -6.3% | $-2842.59 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11713 | 47.9 | 48.4 | $-6570.02 |
| ETH | 12710 | 47.9 | 47.4 | $-6330.38 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
