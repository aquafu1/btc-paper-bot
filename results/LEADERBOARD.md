# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 6:05 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1720 windows, 40186 settled trades, 330 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 873 | 33.8 | 35.2 | $-755.97 | -8.7% | $244.03 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3929 | 50.8 | 49.9 | $-1045.59 | -2.7% | $-45.59 | -1.7 | done | can't tell from luck |
| value_ev10 | 2047 | 38.0 | 39.0 | $-1291.41 | -6.3% | $-291.41 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3266 | 51.1 | 50.9 | $-1411.28 | -4.3% | $-411.28 | -2.5 | done | losing for real |
| value_ev5 | 3050 | 40.0 | 40.9 | $-1824.50 | -6.0% | $-824.50 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3266 | 48.9 | 49.2 | $-1837.21 | -5.6% | $-837.21 | -3.2 | done | losing for real |
| trend_filter | 2336 | 48.3 | 50.3 | $-2176.85 | -9.3% | $-1176.85 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3929 | 49.2 | 50.2 | $-2370.63 | -6.0% | $-1370.63 | -3.8 | done | losing for real |
| coinflip | 5830 | 50.1 | 49.8 | $-2403.13 | -4.1% | $-1403.13 | -3.2 | done | losing for real |
| always_up | 5830 | 48.3 | 49.0 | $-3579.23 | -6.1% | $-2579.23 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5830 | 50.2 | 51.3 | $-3631.33 | -6.2% | $-2631.33 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10976 | 47.9 | 48.5 | $-6438.12 |
| ETH | 11900 | 47.8 | 47.5 | $-6304.79 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
