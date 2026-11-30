# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 9:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1831 windows, 41708 settled trades, 433 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4066 | 50.7 | 49.7 | $-1064.76 | -2.6% | $-64.76 | -1.7 | done | can't tell from luck |
| value_ev10 | 2144 | 38.2 | 39.0 | $-1256.29 | -5.9% | $-256.29 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3375 | 51.3 | 50.9 | $-1346.65 | -4.0% | $-346.65 | -2.4 | done | losing for real |
| value_ev5 | 3190 | 40.2 | 40.9 | $-1775.95 | -5.6% | $-775.95 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3375 | 48.7 | 49.1 | $-1903.72 | -5.6% | $-903.72 | -3.3 | done | losing for real |
| trend_filter | 2416 | 48.3 | 50.2 | $-2224.49 | -9.2% | $-1224.49 | -4.6 | done | losing for real |
| coinflip | 6053 | 50.2 | 49.8 | $-2326.70 | -3.8% | $-1326.70 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4066 | 49.3 | 50.3 | $-2411.89 | -5.9% | $-1411.89 | -3.8 | done | losing for real |
| always_up | 6053 | 48.5 | 49.0 | $-3509.07 | -5.8% | $-2509.07 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6053 | 50.1 | 51.2 | $-3857.89 | -6.4% | $-2857.89 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11695 | 47.9 | 48.4 | $-6560.55 |
| ETH | 12703 | 47.9 | 47.4 | $-6327.90 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
