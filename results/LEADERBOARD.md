# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 9:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1687 windows, 39806 settled trades, 332 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 856 | 34.0 | 35.2 | $-715.22 | -8.4% | $284.78 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3904 | 50.8 | 49.9 | $-1009.41 | -2.6% | $-9.41 | -1.6 | done | can't tell from luck |
| value_ev10 | 2012 | 38.3 | 39.0 | $-1137.93 | -5.7% | $-137.93 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3258 | 51.2 | 50.9 | $-1390.69 | -4.3% | $-390.69 | -2.5 | done | losing for real |
| value_ev5 | 3000 | 40.3 | 41.0 | $-1618.85 | -5.4% | $-618.85 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3258 | 48.8 | 49.2 | $-1849.29 | -5.7% | $-849.29 | -3.2 | done | losing for real |
| trend_filter | 2322 | 48.3 | 50.4 | $-2158.43 | -9.3% | $-1158.43 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3904 | 49.2 | 50.2 | $-2393.67 | -6.1% | $-1393.67 | -3.9 | done | losing for real |
| coinflip | 5764 | 50.0 | 49.9 | $-2459.15 | -4.3% | $-1459.15 | -3.2 | done | losing for real |
| always_up | 5764 | 48.3 | 49.1 | $-3552.71 | -6.2% | $-2552.71 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5764 | 50.1 | 51.3 | $-3616.65 | -6.3% | $-2616.65 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10794 | 47.9 | 48.5 | $-6116.59 |
| ETH | 11702 | 47.8 | 47.6 | $-6201.17 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
