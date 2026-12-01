# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 1:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1942 windows, 43345 settled trades, 388 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 974 | 34.4 | 35.2 | $-659.40 | -6.8% | $340.60 | -1.6 | done | can't tell from luck |
| value_ev10 | 2244 | 38.8 | 39.0 | $-970.91 | -4.3% | $29.09 | -1.7 | done | can't tell from luck |
| reversal_15m_0.10pct | 4215 | 50.4 | 49.7 | $-1261.66 | -3.0% | $-261.66 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3516 | 51.2 | 50.9 | $-1436.43 | -4.1% | $-436.43 | -2.5 | done | losing for real |
| value_ev5 | 3337 | 40.7 | 41.0 | $-1475.18 | -4.4% | $-475.18 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3516 | 48.8 | 49.1 | $-1906.53 | -5.4% | $-906.53 | -3.2 | done | losing for real |
| momentum_15m_0.10pct | 4215 | 49.6 | 50.3 | $-2197.73 | -5.2% | $-1197.73 | -3.4 | done | losing for real |
| trend_filter | 2503 | 48.4 | 50.2 | $-2206.08 | -8.8% | $-1206.08 | -4.5 | done | losing for real |
| coinflip | 6275 | 50.2 | 49.9 | $-2396.24 | -3.8% | $-1396.24 | -3.0 | done | losing for real |
| always_up | 6275 | 48.5 | 49.0 | $-3523.84 | -5.6% | $-2523.84 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6275 | 50.2 | 51.2 | $-3788.72 | -6.0% | $-2788.72 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12488 | 48.1 | 48.4 | $-6257.86 |
| ETH | 13547 | 48.0 | 47.4 | $-5980.63 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
