# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 5:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1957 windows, 43566 settled trades, 358 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 985 | 34.7 | 35.3 | $-606.74 | -6.2% | $393.26 | -1.5 | done | can't tell from luck |
| value_ev10 | 2263 | 39.0 | 39.0 | $-881.35 | -3.9% | $118.65 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4233 | 50.4 | 49.7 | $-1220.56 | -2.9% | $-220.56 | -1.9 | done | can't tell from luck |
| value_ev5 | 3361 | 40.8 | 41.0 | $-1415.32 | -4.2% | $-415.32 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3529 | 51.1 | 50.9 | $-1484.24 | -4.2% | $-484.24 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3529 | 48.9 | 49.1 | $-1847.99 | -5.2% | $-847.99 | -3.1 | done | losing for real |
| trend_filter | 2515 | 48.5 | 50.2 | $-2170.21 | -8.6% | $-1170.21 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4233 | 49.6 | 50.3 | $-2230.21 | -5.3% | $-1230.21 | -3.5 | done | losing for real |
| coinflip | 6306 | 50.2 | 49.9 | $-2392.64 | -3.8% | $-1392.64 | -3.0 | done | losing for real |
| always_up | 6306 | 48.6 | 49.0 | $-3391.13 | -5.4% | $-2391.13 | -4.2 | done | losing for real |
| momentum_5m_0.00pct | 6306 | 50.2 | 51.2 | $-3809.94 | -6.0% | $-2809.94 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12592 | 48.2 | 48.4 | $-6076.97 |
| ETH | 13664 | 48.1 | 47.4 | $-5789.12 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
