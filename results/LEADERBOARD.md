# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 12:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1699 windows, 39957 settled trades, 344 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 862 | 34.0 | 35.2 | $-732.42 | -8.5% | $267.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3915 | 50.7 | 49.9 | $-1079.84 | -2.8% | $-79.84 | -1.7 | done | can't tell from luck |
| value_ev10 | 2025 | 38.3 | 39.0 | $-1178.16 | -5.8% | $-178.16 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3263 | 51.1 | 50.9 | $-1401.58 | -4.3% | $-401.58 | -2.5 | done | losing for real |
| value_ev5 | 3018 | 40.2 | 41.0 | $-1686.98 | -5.6% | $-686.98 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3263 | 48.9 | 49.2 | $-1842.24 | -5.6% | $-842.24 | -3.2 | done | losing for real |
| trend_filter | 2329 | 48.3 | 50.4 | $-2161.25 | -9.3% | $-1161.25 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3915 | 49.3 | 50.2 | $-2340.42 | -6.0% | $-1340.42 | -3.8 | done | losing for real |
| coinflip | 5789 | 50.0 | 49.9 | $-2456.45 | -4.2% | $-1456.45 | -3.2 | done | losing for real |
| momentum_5m_0.00pct | 5789 | 50.2 | 51.3 | $-3561.36 | -6.2% | $-2561.36 | -4.8 | done | losing for real |
| always_up | 5789 | 48.3 | 49.0 | $-3583.02 | -6.2% | $-2583.02 | -4.7 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10870 | 47.9 | 48.5 | $-6173.63 |
| ETH | 11777 | 47.9 | 47.6 | $-6265.87 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
