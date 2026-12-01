# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 11:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1981 windows, 43904 settled trades, 381 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 998 | 34.6 | 35.3 | $-659.58 | -6.6% | $340.42 | -1.6 | done | can't tell from luck |
| value_ev10 | 2289 | 39.0 | 39.0 | $-914.50 | -4.0% | $85.50 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4266 | 50.4 | 49.7 | $-1219.56 | -2.9% | $-219.56 | -1.8 | done | can't tell from luck |
| value_ev5 | 3391 | 40.8 | 41.0 | $-1448.54 | -4.3% | $-448.54 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3552 | 51.1 | 50.8 | $-1483.28 | -4.2% | $-483.28 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3552 | 48.9 | 49.1 | $-1872.24 | -5.3% | $-872.24 | -3.1 | done | losing for real |
| trend_filter | 2531 | 48.4 | 50.2 | $-2187.51 | -8.6% | $-1187.51 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4266 | 49.6 | 50.2 | $-2260.68 | -5.3% | $-1260.68 | -3.5 | done | losing for real |
| coinflip | 6353 | 50.2 | 49.9 | $-2370.40 | -3.7% | $-1370.40 | -3.0 | done | losing for real |
| always_up | 6353 | 48.5 | 49.0 | $-3527.49 | -5.6% | $-2527.49 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6353 | 50.1 | 51.2 | $-3866.92 | -6.1% | $-2866.92 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12759 | 48.2 | 48.4 | $-6189.40 |
| ETH | 13835 | 48.0 | 47.4 | $-6037.06 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
