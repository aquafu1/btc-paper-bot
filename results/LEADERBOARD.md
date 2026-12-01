# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 8:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1969 windows, 43710 settled trades, 385 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 990 | 34.5 | 35.3 | $-656.74 | -6.6% | $343.26 | -1.6 | done | can't tell from luck |
| value_ev10 | 2274 | 39.0 | 39.0 | $-897.12 | -3.9% | $102.88 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4246 | 50.4 | 49.7 | $-1227.43 | -2.9% | $-227.43 | -1.9 | done | can't tell from luck |
| value_ev5 | 3375 | 40.8 | 41.0 | $-1442.31 | -4.3% | $-442.31 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3537 | 51.1 | 50.9 | $-1477.67 | -4.2% | $-477.67 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3537 | 48.9 | 49.1 | $-1864.05 | -5.3% | $-864.05 | -3.1 | done | losing for real |
| trend_filter | 2521 | 48.5 | 50.2 | $-2161.77 | -8.6% | $-1161.77 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4246 | 49.6 | 50.2 | $-2230.47 | -5.3% | $-1230.47 | -3.4 | done | losing for real |
| coinflip | 6328 | 50.3 | 49.9 | $-2318.53 | -3.7% | $-1318.53 | -2.9 | done | losing for real |
| always_up | 6328 | 48.5 | 49.0 | $-3501.05 | -5.5% | $-2501.05 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6328 | 50.1 | 51.2 | $-3830.54 | -6.1% | $-2830.54 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12666 | 48.2 | 48.4 | $-6156.22 |
| ETH | 13734 | 48.0 | 47.4 | $-5867.25 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
