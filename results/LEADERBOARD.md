# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 3:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1852 windows, 41966 settled trades, 349 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 919 | 33.7 | 35.1 | $-789.78 | -8.6% | $210.22 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4090 | 50.6 | 49.7 | $-1103.37 | -2.7% | $-103.37 | -1.7 | done | can't tell from luck |
| value_ev10 | 2156 | 38.2 | 39.0 | $-1268.96 | -5.9% | $-268.96 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3393 | 51.3 | 50.9 | $-1355.18 | -4.0% | $-355.18 | -2.4 | done | losing for real |
| value_ev5 | 3213 | 40.2 | 41.0 | $-1823.64 | -5.7% | $-823.64 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3393 | 48.7 | 49.1 | $-1896.06 | -5.6% | $-896.06 | -3.2 | done | losing for real |
| trend_filter | 2427 | 48.4 | 50.2 | $-2178.39 | -9.0% | $-1178.39 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4090 | 49.4 | 50.3 | $-2381.27 | -5.8% | $-1381.27 | -3.8 | done | losing for real |
| coinflip | 6095 | 50.1 | 49.9 | $-2457.34 | -4.0% | $-1457.34 | -3.2 | done | losing for real |
| always_up | 6095 | 48.4 | 49.0 | $-3599.24 | -5.9% | $-2599.24 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6095 | 50.2 | 51.2 | $-3790.74 | -6.2% | $-2790.74 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11822 | 47.9 | 48.5 | $-6657.86 |
| ETH | 12834 | 47.9 | 47.4 | $-6401.90 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
