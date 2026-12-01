# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 11:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1933 windows, 43206 settled trades, 427 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 963 | 34.0 | 35.2 | $-782.28 | -8.1% | $217.72 | -1.9 | done | can't tell from luck |
| value_ev10 | 2229 | 38.5 | 39.0 | $-1138.17 | -5.1% | $-138.17 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4203 | 50.4 | 49.7 | $-1244.75 | -3.0% | $-244.75 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3511 | 51.2 | 50.9 | $-1444.10 | -4.1% | $-444.10 | -2.5 | done | losing for real |
| value_ev5 | 3321 | 40.6 | 41.0 | $-1632.44 | -4.9% | $-632.44 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3511 | 48.8 | 49.1 | $-1892.98 | -5.4% | $-892.98 | -3.2 | done | losing for real |
| trend_filter | 2497 | 48.4 | 50.2 | $-2204.35 | -8.8% | $-1204.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4203 | 49.6 | 50.3 | $-2278.92 | -5.4% | $-1278.92 | -3.6 | done | losing for real |
| coinflip | 6256 | 50.3 | 49.9 | $-2331.86 | -3.7% | $-1331.86 | -3.0 | done | losing for real |
| always_up | 6256 | 48.5 | 49.0 | $-3556.13 | -5.7% | $-2556.13 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6256 | 50.2 | 51.2 | $-3843.76 | -6.1% | $-2843.76 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12413 | 48.1 | 48.5 | $-6526.22 |
| ETH | 13483 | 48.0 | 47.4 | $-6239.30 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
