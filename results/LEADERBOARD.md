# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1779 windows, 40930 settled trades, 393 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 897 | 33.9 | 35.2 | $-736.42 | -8.2% | $263.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3987 | 50.7 | 49.8 | $-1050.37 | -2.6% | $-50.37 | -1.6 | done | can't tell from luck |
| value_ev10 | 2103 | 38.1 | 39.0 | $-1256.16 | -6.0% | $-256.16 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3310 | 51.2 | 50.9 | $-1363.65 | -4.1% | $-363.65 | -2.4 | done | losing for real |
| value_ev5 | 3127 | 40.1 | 40.9 | $-1765.30 | -5.6% | $-765.30 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3310 | 48.8 | 49.2 | $-1864.66 | -5.6% | $-864.66 | -3.2 | done | losing for real |
| trend_filter | 2365 | 48.2 | 50.3 | $-2207.73 | -9.3% | $-1207.73 | -4.7 | done | losing for real |
| coinflip | 5948 | 50.2 | 49.9 | $-2288.26 | -3.8% | $-1288.26 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3987 | 49.3 | 50.3 | $-2356.03 | -5.9% | $-1356.03 | -3.8 | done | losing for real |
| always_up | 5948 | 48.4 | 49.0 | $-3584.49 | -6.0% | $-2584.49 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5948 | 50.1 | 51.3 | $-3802.26 | -6.4% | $-2802.26 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11322 | 47.9 | 48.5 | $-6332.74 |
| ETH | 12298 | 47.8 | 47.5 | $-6358.36 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
