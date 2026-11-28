# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 10:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1691 windows, 39851 settled trades, 341 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 859 | 33.9 | 35.2 | $-745.22 | -8.7% | $254.78 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3907 | 50.8 | 49.9 | $-1021.94 | -2.6% | $-21.94 | -1.6 | done | can't tell from luck |
| value_ev10 | 2016 | 38.2 | 39.0 | $-1177.93 | -5.8% | $-177.93 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3259 | 51.2 | 50.9 | $-1400.69 | -4.3% | $-400.69 | -2.5 | done | losing for real |
| value_ev5 | 3005 | 40.2 | 41.0 | $-1668.85 | -5.6% | $-668.85 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3259 | 48.8 | 49.2 | $-1839.20 | -5.6% | $-839.20 | -3.2 | done | losing for real |
| trend_filter | 2323 | 48.3 | 50.4 | $-2148.35 | -9.2% | $-1148.35 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3907 | 49.2 | 50.2 | $-2383.28 | -6.1% | $-1383.28 | -3.8 | done | losing for real |
| coinflip | 5772 | 50.0 | 49.9 | $-2464.04 | -4.3% | $-1464.04 | -3.3 | done | losing for real |
| always_up | 5772 | 48.3 | 49.0 | $-3565.26 | -6.2% | $-2565.26 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5772 | 50.2 | 51.3 | $-3598.62 | -6.2% | $-2598.62 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10817 | 47.9 | 48.5 | $-6155.41 |
| ETH | 11724 | 47.8 | 47.6 | $-6273.74 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
