# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 9:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1926 windows, 43116 settled trades, 429 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 959 | 33.9 | 35.3 | $-823.16 | -8.6% | $176.84 | -2.0 | done | losing for real |
| value_ev10 | 2223 | 38.5 | 39.0 | $-1182.17 | -5.3% | $-182.17 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4196 | 50.4 | 49.7 | $-1219.49 | -2.9% | $-219.49 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3503 | 51.1 | 50.9 | $-1455.21 | -4.2% | $-455.21 | -2.5 | done | losing for real |
| value_ev5 | 3314 | 40.6 | 41.0 | $-1666.44 | -5.0% | $-666.44 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3503 | 48.9 | 49.1 | $-1864.43 | -5.3% | $-864.43 | -3.1 | done | losing for real |
| trend_filter | 2490 | 48.4 | 50.2 | $-2185.81 | -8.8% | $-1185.81 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4196 | 49.6 | 50.3 | $-2293.32 | -5.5% | $-1293.32 | -3.6 | done | losing for real |
| coinflip | 6244 | 50.3 | 49.9 | $-2302.74 | -3.7% | $-1302.74 | -2.9 | done | losing for real |
| always_up | 6244 | 48.5 | 49.0 | $-3549.20 | -5.7% | $-2549.20 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6244 | 50.2 | 51.2 | $-3823.74 | -6.1% | $-2823.74 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12371 | 48.1 | 48.5 | $-6444.29 |
| ETH | 13435 | 48.0 | 47.4 | $-6337.20 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
