# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 3:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1951 windows, 43468 settled trades, 381 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 981 | 34.6 | 35.3 | $-634.02 | -6.5% | $365.98 | -1.5 | done | can't tell from luck |
| value_ev10 | 2255 | 38.9 | 39.0 | $-912.91 | -4.0% | $87.09 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4225 | 50.4 | 49.7 | $-1261.80 | -3.0% | $-261.80 | -1.9 | done | can't tell from luck |
| value_ev5 | 3351 | 40.7 | 41.0 | $-1447.18 | -4.3% | $-447.18 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3523 | 51.1 | 50.9 | $-1460.76 | -4.1% | $-460.76 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3523 | 48.9 | 49.1 | $-1863.07 | -5.3% | $-863.07 | -3.1 | done | losing for real |
| momentum_15m_0.10pct | 4225 | 49.6 | 50.3 | $-2189.79 | -5.2% | $-1189.79 | -3.4 | done | losing for real |
| trend_filter | 2509 | 48.4 | 50.2 | $-2203.72 | -8.8% | $-1203.72 | -4.5 | done | losing for real |
| coinflip | 6292 | 50.2 | 49.9 | $-2400.37 | -3.8% | $-1400.37 | -3.0 | done | losing for real |
| always_up | 6292 | 48.6 | 49.0 | $-3443.53 | -5.5% | $-2443.53 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6292 | 50.1 | 51.2 | $-3821.13 | -6.1% | $-2821.13 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12544 | 48.1 | 48.4 | $-6136.67 |
| ETH | 13614 | 48.0 | 47.4 | $-5917.38 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
