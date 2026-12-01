# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1987 windows, 44020 settled trades, 389 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 1009 | 34.2 | 35.4 | $-769.58 | -7.6% | $230.42 | -1.8 | done | can't tell from luck |
| value_ev10 | 2302 | 38.8 | 39.0 | $-1019.00 | -4.4% | $-19.00 | -1.7 | done | can't tell from luck |
| reversal_15m_0.10pct | 4276 | 50.5 | 49.7 | $-1213.22 | -2.8% | $-213.22 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3560 | 51.1 | 50.8 | $-1475.49 | -4.1% | $-475.49 | -2.5 | done | losing for real |
| value_ev5 | 3404 | 40.7 | 41.0 | $-1553.04 | -4.6% | $-553.04 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3560 | 48.9 | 49.1 | $-1903.32 | -5.3% | $-903.32 | -3.2 | done | losing for real |
| trend_filter | 2535 | 48.4 | 50.2 | $-2193.92 | -8.7% | $-1193.92 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4276 | 49.5 | 50.2 | $-2311.97 | -5.4% | $-1311.97 | -3.6 | done | losing for real |
| coinflip | 6366 | 50.2 | 49.8 | $-2449.39 | -3.8% | $-1449.39 | -3.1 | done | losing for real |
| always_up | 6366 | 48.5 | 49.0 | $-3536.18 | -5.6% | $-2536.18 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6366 | 50.2 | 51.2 | $-3852.63 | -6.1% | $-2852.63 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12819 | 48.1 | 48.4 | $-6380.13 |
| ETH | 13891 | 47.9 | 47.3 | $-6313.36 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
