# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 6:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1771 windows, 40823 settled trades, 390 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 894 | 33.8 | 35.2 | $-763.18 | -8.5% | $236.82 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3977 | 50.6 | 49.8 | $-1141.85 | -2.9% | $-141.85 | -1.8 | done | can't tell from luck |
| value_ev10 | 2097 | 38.0 | 39.0 | $-1311.58 | -6.3% | $-311.58 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3302 | 51.1 | 50.9 | $-1425.12 | -4.3% | $-425.12 | -2.5 | done | losing for real |
| value_ev5 | 3117 | 40.1 | 40.9 | $-1824.39 | -5.9% | $-824.39 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3302 | 48.9 | 49.2 | $-1826.16 | -5.5% | $-826.16 | -3.2 | done | losing for real |
| trend_filter | 2361 | 48.3 | 50.3 | $-2192.46 | -9.3% | $-1192.46 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3977 | 49.4 | 50.2 | $-2292.99 | -5.8% | $-1292.99 | -3.7 | done | losing for real |
| coinflip | 5932 | 50.2 | 49.9 | $-2304.98 | -3.9% | $-1304.98 | -3.0 | done | losing for real |
| always_up | 5932 | 48.4 | 49.0 | $-3571.36 | -6.0% | $-2571.36 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5932 | 50.1 | 51.3 | $-3811.66 | -6.4% | $-2811.66 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11266 | 47.9 | 48.5 | $-6362.20 |
| ETH | 12247 | 47.8 | 47.5 | $-6519.29 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
