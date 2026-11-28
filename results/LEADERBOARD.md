# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 9:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1686 windows, 39790 settled trades, 332 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 856 | 34.0 | 35.2 | $-715.22 | -8.4% | $284.78 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3903 | 50.8 | 49.9 | $-1022.01 | -2.6% | $-22.01 | -1.6 | done | can't tell from luck |
| value_ev10 | 2012 | 38.3 | 39.0 | $-1137.93 | -5.7% | $-137.93 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3256 | 51.1 | 50.9 | $-1414.90 | -4.3% | $-414.90 | -2.5 | done | losing for real |
| value_ev5 | 2998 | 40.3 | 41.0 | $-1643.06 | -5.5% | $-643.06 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3256 | 48.9 | 49.2 | $-1829.29 | -5.6% | $-829.29 | -3.2 | done | losing for real |
| trend_filter | 2320 | 48.3 | 50.4 | $-2138.43 | -9.2% | $-1138.43 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 3903 | 49.2 | 50.2 | $-2383.67 | -6.1% | $-1383.67 | -3.8 | done | losing for real |
| coinflip | 5762 | 50.0 | 49.9 | $-2483.36 | -4.3% | $-1483.36 | -3.3 | done | losing for real |
| always_up | 5762 | 48.3 | 49.0 | $-3532.71 | -6.1% | $-2532.71 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5762 | 50.2 | 51.3 | $-3596.65 | -6.2% | $-2596.65 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10787 | 47.9 | 48.5 | $-6111.43 |
| ETH | 11693 | 47.8 | 47.6 | $-6201.57 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
