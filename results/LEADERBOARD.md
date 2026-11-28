# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 10:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1689 windows, 39834 settled trades, 340 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 858 | 33.9 | 35.2 | $-735.22 | -8.6% | $264.78 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3906 | 50.8 | 49.9 | $-1029.41 | -2.6% | $-29.41 | -1.6 | done | can't tell from luck |
| value_ev10 | 2014 | 38.3 | 39.0 | $-1157.93 | -5.7% | $-157.93 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3259 | 51.2 | 50.9 | $-1400.69 | -4.3% | $-400.69 | -2.5 | done | losing for real |
| value_ev5 | 3002 | 40.3 | 41.0 | $-1638.85 | -5.5% | $-638.85 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3259 | 48.8 | 49.2 | $-1839.20 | -5.6% | $-839.20 | -3.2 | done | losing for real |
| trend_filter | 2323 | 48.3 | 50.4 | $-2148.35 | -9.2% | $-1148.35 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3906 | 49.2 | 50.2 | $-2373.28 | -6.1% | $-1373.28 | -3.8 | done | losing for real |
| coinflip | 5769 | 50.0 | 49.9 | $-2481.28 | -4.3% | $-1481.28 | -3.3 | done | losing for real |
| always_up | 5769 | 48.3 | 49.1 | $-3535.26 | -6.1% | $-2535.26 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5769 | 50.2 | 51.3 | $-3598.39 | -6.2% | $-2598.39 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10811 | 47.9 | 48.5 | $-6125.20 |
| ETH | 11713 | 47.8 | 47.6 | $-6228.43 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
