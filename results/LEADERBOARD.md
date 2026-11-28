# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 8:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1683 windows, 39751 settled trades, 330 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 852 | 34.0 | 35.2 | $-714.92 | -8.4% | $285.08 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3902 | 50.8 | 49.9 | $-1012.01 | -2.6% | $-12.01 | -1.6 | done | can't tell from luck |
| value_ev10 | 2008 | 38.3 | 39.0 | $-1137.63 | -5.7% | $-137.63 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3252 | 51.2 | 50.9 | $-1388.97 | -4.3% | $-388.97 | -2.5 | done | losing for real |
| value_ev5 | 2994 | 40.3 | 41.0 | $-1642.76 | -5.5% | $-642.76 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3252 | 48.8 | 49.3 | $-1861.92 | -5.7% | $-861.92 | -3.3 | done | losing for real |
| trend_filter | 2318 | 48.3 | 50.3 | $-2151.37 | -9.3% | $-1151.37 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3902 | 49.2 | 50.2 | $-2392.10 | -6.1% | $-1392.10 | -3.9 | done | losing for real |
| coinflip | 5757 | 50.0 | 49.9 | $-2465.87 | -4.3% | $-1465.87 | -3.3 | done | losing for real |
| always_up | 5757 | 48.3 | 49.1 | $-3573.78 | -6.2% | $-2573.78 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5757 | 50.1 | 51.3 | $-3612.09 | -6.3% | $-2612.09 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10770 | 47.9 | 48.6 | $-6050.05 |
| ETH | 11671 | 47.8 | 47.6 | $-6319.12 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
