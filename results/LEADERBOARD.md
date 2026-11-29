# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 6:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1723 windows, 40232 settled trades, 341 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 876 | 33.7 | 35.2 | $-785.97 | -9.0% | $214.03 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 3932 | 50.7 | 49.9 | $-1059.78 | -2.7% | $-59.78 | -1.7 | done | can't tell from luck |
| value_ev10 | 2053 | 37.9 | 39.0 | $-1351.41 | -6.6% | $-351.41 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3267 | 51.1 | 50.9 | $-1405.47 | -4.3% | $-405.47 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3267 | 48.9 | 49.2 | $-1847.21 | -5.7% | $-847.21 | -3.2 | done | losing for real |
| value_ev5 | 3056 | 40.0 | 40.9 | $-1884.50 | -6.2% | $-884.50 | -2.9 | done | losing for real |
| trend_filter | 2338 | 48.3 | 50.3 | $-2180.52 | -9.3% | $-1180.52 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3932 | 49.3 | 50.2 | $-2367.13 | -6.0% | $-1367.13 | -3.8 | done | losing for real |
| coinflip | 5837 | 50.1 | 49.8 | $-2423.62 | -4.2% | $-1423.62 | -3.2 | done | losing for real |
| always_up | 5837 | 48.3 | 49.0 | $-3633.42 | -6.2% | $-2633.42 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5837 | 50.2 | 51.3 | $-3634.39 | -6.2% | $-2634.39 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10992 | 47.9 | 48.5 | $-6514.19 |
| ETH | 11930 | 47.8 | 47.5 | $-6474.99 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
