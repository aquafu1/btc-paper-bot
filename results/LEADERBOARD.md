# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 11:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1694 windows, 39886 settled trades, 337 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 859 | 33.9 | 35.2 | $-745.22 | -8.7% | $254.78 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3911 | 50.8 | 49.9 | $-1039.84 | -2.7% | $-39.84 | -1.7 | done | can't tell from luck |
| value_ev10 | 2018 | 38.2 | 39.0 | $-1197.93 | -5.9% | $-197.93 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3259 | 51.2 | 50.9 | $-1400.69 | -4.3% | $-400.69 | -2.5 | done | losing for real |
| value_ev5 | 3009 | 40.2 | 41.0 | $-1686.75 | -5.6% | $-686.75 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3259 | 48.8 | 49.2 | $-1839.20 | -5.6% | $-839.20 | -3.2 | done | losing for real |
| trend_filter | 2326 | 48.3 | 50.4 | $-2146.13 | -9.2% | $-1146.13 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3911 | 49.2 | 50.2 | $-2370.40 | -6.1% | $-1370.40 | -3.8 | done | losing for real |
| coinflip | 5778 | 50.0 | 49.9 | $-2451.08 | -4.2% | $-1451.08 | -3.2 | done | losing for real |
| always_up | 5778 | 48.3 | 49.1 | $-3534.21 | -6.1% | $-2534.21 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5778 | 50.2 | 51.3 | $-3567.57 | -6.2% | $-2567.57 | -4.8 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10833 | 47.9 | 48.5 | $-6196.84 |
| ETH | 11743 | 47.9 | 47.6 | $-6197.96 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
