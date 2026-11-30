# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 5:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1908 windows, 42819 settled trades, 426 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 946 | 33.6 | 35.2 | $-868.40 | -9.2% | $131.60 | -2.2 | done | losing for real |
| reversal_15m_0.10pct | 4166 | 50.5 | 49.7 | $-1200.54 | -2.9% | $-200.54 | -1.8 | done | can't tell from luck |
| value_ev10 | 2206 | 38.3 | 39.1 | $-1250.64 | -5.7% | $-250.64 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3478 | 51.2 | 50.9 | $-1435.71 | -4.1% | $-435.71 | -2.5 | done | losing for real |
| value_ev5 | 3287 | 40.4 | 41.0 | $-1741.43 | -5.3% | $-741.43 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3478 | 48.8 | 49.1 | $-1849.14 | -5.3% | $-849.14 | -3.1 | done | losing for real |
| trend_filter | 2474 | 48.5 | 50.2 | $-2145.07 | -8.7% | $-1145.07 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4166 | 49.5 | 50.3 | $-2314.09 | -5.6% | $-1314.09 | -3.6 | done | losing for real |
| coinflip | 6206 | 50.2 | 49.9 | $-2378.83 | -3.8% | $-1378.83 | -3.0 | done | losing for real |
| always_up | 6206 | 48.4 | 49.0 | $-3651.26 | -5.9% | $-2651.26 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6206 | 50.2 | 51.2 | $-3775.50 | -6.1% | $-2775.50 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12228 | 48.1 | 48.5 | $-6534.13 |
| ETH | 13281 | 47.9 | 47.4 | $-6492.26 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
