# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 9:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1926 windows, 43101 settled trades, 444 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 959 | 33.9 | 35.3 | $-823.16 | -8.6% | $176.84 | -2.0 | done | losing for real |
| value_ev10 | 2223 | 38.5 | 39.0 | $-1182.17 | -5.3% | $-182.17 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4194 | 50.5 | 49.7 | $-1199.49 | -2.9% | $-199.49 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3501 | 51.2 | 50.9 | $-1435.21 | -4.1% | $-435.21 | -2.5 | done | losing for real |
| value_ev5 | 3313 | 40.5 | 41.0 | $-1677.59 | -5.1% | $-677.59 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3501 | 48.8 | 49.1 | $-1886.75 | -5.4% | $-886.75 | -3.2 | done | losing for real |
| trend_filter | 2490 | 48.4 | 50.2 | $-2185.81 | -8.8% | $-1185.81 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4194 | 49.5 | 50.3 | $-2315.64 | -5.5% | $-1315.64 | -3.6 | done | losing for real |
| coinflip | 6242 | 50.3 | 49.9 | $-2325.06 | -3.7% | $-1325.06 | -2.9 | done | losing for real |
| always_up | 6242 | 48.5 | 49.0 | $-3571.52 | -5.7% | $-2571.52 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6242 | 50.2 | 51.2 | $-3803.74 | -6.1% | $-2803.74 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12363 | 48.1 | 48.5 | $-6470.05 |
| ETH | 13428 | 48.0 | 47.4 | $-6351.85 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
