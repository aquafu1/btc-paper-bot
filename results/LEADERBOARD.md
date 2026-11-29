# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 10:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1787 windows, 41049 settled trades, 365 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 900 | 33.8 | 35.2 | $-766.42 | -8.5% | $233.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 4002 | 50.7 | 49.8 | $-1041.39 | -2.6% | $-41.39 | -1.6 | done | can't tell from luck |
| value_ev10 | 2109 | 38.0 | 39.0 | $-1316.16 | -6.2% | $-316.16 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3316 | 51.2 | 50.9 | $-1371.42 | -4.1% | $-371.42 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3316 | 48.8 | 49.2 | $-1868.22 | -5.6% | $-868.22 | -3.2 | done | losing for real |
| value_ev5 | 3138 | 40.0 | 40.9 | $-1875.30 | -6.0% | $-875.30 | -2.8 | done | losing for real |
| trend_filter | 2371 | 48.2 | 50.3 | $-2231.18 | -9.4% | $-1231.18 | -4.7 | done | losing for real |
| coinflip | 5965 | 50.2 | 49.9 | $-2297.82 | -3.9% | $-1297.82 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4002 | 49.3 | 50.3 | $-2400.16 | -6.0% | $-1400.16 | -3.8 | done | losing for real |
| always_up | 5965 | 48.4 | 49.0 | $-3604.39 | -6.0% | $-2604.39 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5965 | 50.1 | 51.3 | $-3846.89 | -6.4% | $-2846.89 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11379 | 47.9 | 48.5 | $-6471.96 |
| ETH | 12360 | 47.8 | 47.5 | $-6563.15 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
