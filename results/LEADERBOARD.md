# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 3:00 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1948 windows, 43430 settled trades, 363 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 979 | 34.6 | 35.3 | $-614.02 | -6.3% | $385.98 | -1.5 | done | can't tell from luck |
| value_ev10 | 2252 | 38.9 | 39.0 | $-908.41 | -4.0% | $91.59 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4222 | 50.4 | 49.7 | $-1231.80 | -2.9% | $-231.80 | -1.9 | done | can't tell from luck |
| value_ev5 | 3347 | 40.8 | 41.0 | $-1432.68 | -4.3% | $-432.68 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3521 | 51.2 | 50.9 | $-1440.76 | -4.1% | $-440.76 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3521 | 48.8 | 49.1 | $-1887.70 | -5.4% | $-887.70 | -3.2 | done | losing for real |
| trend_filter | 2508 | 48.4 | 50.2 | $-2215.33 | -8.8% | $-1215.33 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4222 | 49.6 | 50.3 | $-2222.15 | -5.3% | $-1222.15 | -3.4 | done | losing for real |
| coinflip | 6286 | 50.2 | 49.9 | $-2440.64 | -3.9% | $-1440.64 | -3.1 | done | losing for real |
| always_up | 6286 | 48.5 | 49.0 | $-3487.21 | -5.5% | $-2487.21 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6286 | 50.1 | 51.2 | $-3820.08 | -6.1% | $-2820.08 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12523 | 48.1 | 48.4 | $-6219.61 |
| ETH | 13597 | 48.0 | 47.4 | $-5896.94 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
