# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1938 windows, 43280 settled trades, 392 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 971 | 34.3 | 35.3 | $-710.18 | -7.3% | $289.82 | -1.7 | done | can't tell from luck |
| value_ev10 | 2239 | 38.7 | 39.0 | $-1033.73 | -4.6% | $-33.73 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 4209 | 50.4 | 49.7 | $-1240.21 | -2.9% | $-240.21 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3512 | 51.1 | 50.9 | $-1454.10 | -4.1% | $-454.10 | -2.5 | done | losing for real |
| value_ev5 | 3331 | 40.7 | 41.0 | $-1528.00 | -4.6% | $-528.00 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3512 | 48.9 | 49.1 | $-1889.13 | -5.4% | $-889.13 | -3.2 | done | losing for real |
| trend_filter | 2499 | 48.4 | 50.2 | $-2224.35 | -8.9% | $-1224.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4209 | 49.6 | 50.3 | $-2264.24 | -5.4% | $-1264.24 | -3.5 | done | losing for real |
| coinflip | 6266 | 50.2 | 49.9 | $-2371.22 | -3.8% | $-1371.22 | -3.0 | done | losing for real |
| always_up | 6266 | 48.5 | 49.0 | $-3556.48 | -5.7% | $-2556.48 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6266 | 50.2 | 51.2 | $-3853.26 | -6.1% | $-2853.26 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12449 | 48.1 | 48.4 | $-6316.18 |
| ETH | 13521 | 48.0 | 47.4 | $-6224.49 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
