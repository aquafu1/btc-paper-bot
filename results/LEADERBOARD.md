# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 6:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1915 windows, 42926 settled trades, 450 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 946 | 33.6 | 35.2 | $-868.40 | -9.2% | $131.60 | -2.2 | done | losing for real |
| value_ev10 | 2209 | 38.4 | 39.1 | $-1217.40 | -5.5% | $-217.40 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4177 | 50.4 | 49.7 | $-1222.65 | -2.9% | $-222.65 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3490 | 51.1 | 50.9 | $-1448.31 | -4.1% | $-448.31 | -2.5 | done | losing for real |
| value_ev5 | 3296 | 40.5 | 41.0 | $-1704.45 | -5.2% | $-704.45 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3490 | 48.9 | 49.1 | $-1850.77 | -5.3% | $-850.77 | -3.1 | done | losing for real |
| trend_filter | 2481 | 48.4 | 50.2 | $-2152.36 | -8.7% | $-1152.36 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4177 | 49.6 | 50.3 | $-2304.51 | -5.5% | $-1304.51 | -3.6 | done | losing for real |
| coinflip | 6220 | 50.3 | 49.9 | $-2351.14 | -3.8% | $-1351.14 | -3.0 | done | losing for real |
| always_up | 6220 | 48.4 | 49.0 | $-3672.91 | -5.9% | $-2672.91 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6220 | 50.2 | 51.2 | $-3795.10 | -6.1% | $-2795.10 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12276 | 48.1 | 48.5 | $-6582.67 |
| ETH | 13340 | 47.9 | 47.4 | $-6421.09 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
