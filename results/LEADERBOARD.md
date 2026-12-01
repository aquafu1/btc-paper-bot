# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 11:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1982 windows, 43912 settled trades, 392 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 998 | 34.6 | 35.3 | $-659.58 | -6.6% | $340.42 | -1.6 | done | can't tell from luck |
| value_ev10 | 2290 | 39.0 | 39.0 | $-899.00 | -3.9% | $101.00 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4266 | 50.4 | 49.7 | $-1219.56 | -2.9% | $-219.56 | -1.8 | done | can't tell from luck |
| value_ev5 | 3392 | 40.8 | 41.0 | $-1433.04 | -4.2% | $-433.04 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3553 | 51.1 | 50.8 | $-1467.78 | -4.1% | $-467.78 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3553 | 48.9 | 49.1 | $-1882.24 | -5.3% | $-882.24 | -3.1 | done | losing for real |
| trend_filter | 2532 | 48.4 | 50.2 | $-2197.51 | -8.7% | $-1197.51 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4266 | 49.6 | 50.2 | $-2260.68 | -5.3% | $-1260.68 | -3.5 | done | losing for real |
| coinflip | 6354 | 50.2 | 49.9 | $-2380.40 | -3.7% | $-1380.40 | -3.0 | done | losing for real |
| always_up | 6354 | 48.5 | 49.0 | $-3511.99 | -5.5% | $-2511.99 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6354 | 50.1 | 51.2 | $-3876.92 | -6.1% | $-2876.92 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12767 | 48.2 | 48.4 | $-6167.40 |
| ETH | 13835 | 48.0 | 47.4 | $-6037.06 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
