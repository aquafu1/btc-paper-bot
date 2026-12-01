# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1937 windows, 43272 settled trades, 392 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 970 | 34.2 | 35.2 | $-723.30 | -7.5% | $276.70 | -1.8 | done | can't tell from luck |
| value_ev10 | 2238 | 38.7 | 39.0 | $-1046.85 | -4.7% | $-46.85 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 4208 | 50.4 | 49.7 | $-1230.21 | -2.9% | $-230.21 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3512 | 51.1 | 50.9 | $-1454.10 | -4.1% | $-454.10 | -2.5 | done | losing for real |
| value_ev5 | 3330 | 40.7 | 41.0 | $-1541.12 | -4.6% | $-541.12 | -2.3 | done | losing for real |
| momentum_60m_0.30pct | 3512 | 48.9 | 49.1 | $-1889.13 | -5.4% | $-889.13 | -3.2 | done | losing for real |
| trend_filter | 2499 | 48.4 | 50.2 | $-2224.35 | -8.9% | $-1224.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4208 | 49.6 | 50.3 | $-2277.36 | -5.4% | $-1277.36 | -3.5 | done | losing for real |
| coinflip | 6265 | 50.2 | 49.9 | $-2361.22 | -3.8% | $-1361.22 | -3.0 | done | losing for real |
| always_up | 6265 | 48.5 | 49.0 | $-3546.48 | -5.7% | $-2546.48 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6265 | 50.2 | 51.2 | $-3866.39 | -6.2% | $-2866.39 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12449 | 48.1 | 48.4 | $-6316.18 |
| ETH | 13513 | 48.0 | 47.4 | $-6260.11 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
