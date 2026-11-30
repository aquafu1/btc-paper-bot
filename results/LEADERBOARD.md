# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 11:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1837 windows, 41776 settled trades, 390 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4073 | 50.7 | 49.7 | $-1074.21 | -2.6% | $-74.21 | -1.7 | done | can't tell from luck |
| value_ev10 | 2147 | 38.1 | 39.0 | $-1266.40 | -5.9% | $-266.40 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3377 | 51.2 | 50.9 | $-1366.65 | -4.0% | $-366.65 | -2.4 | done | losing for real |
| value_ev5 | 3197 | 40.1 | 40.9 | $-1826.06 | -5.7% | $-826.06 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3377 | 48.8 | 49.1 | $-1886.36 | -5.6% | $-886.36 | -3.2 | done | losing for real |
| trend_filter | 2420 | 48.3 | 50.2 | $-2193.87 | -9.1% | $-1193.87 | -4.6 | done | losing for real |
| coinflip | 6065 | 50.2 | 49.8 | $-2396.28 | -4.0% | $-1396.28 | -3.1 | done | losing for real |
| momentum_15m_0.10pct | 4073 | 49.3 | 50.3 | $-2411.90 | -5.9% | $-1411.90 | -3.8 | done | losing for real |
| always_up | 6065 | 48.5 | 49.0 | $-3489.08 | -5.8% | $-2489.08 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6065 | 50.2 | 51.2 | $-3787.87 | -6.2% | $-2787.87 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11729 | 47.9 | 48.4 | $-6584.85 |
| ETH | 12737 | 47.9 | 47.4 | $-6324.87 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
