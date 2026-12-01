# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 9:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1974 windows, 43797 settled trades, 399 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 994 | 34.6 | 35.3 | $-646.27 | -6.5% | $353.73 | -1.6 | done | can't tell from luck |
| value_ev10 | 2280 | 39.0 | 39.0 | $-886.75 | -3.9% | $113.25 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4255 | 50.4 | 49.7 | $-1223.91 | -2.9% | $-223.91 | -1.9 | done | can't tell from luck |
| value_ev5 | 3382 | 40.8 | 41.0 | $-1420.79 | -4.2% | $-420.79 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3544 | 51.1 | 50.9 | $-1483.13 | -4.2% | $-483.13 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3544 | 48.9 | 49.1 | $-1859.20 | -5.2% | $-859.20 | -3.1 | done | losing for real |
| trend_filter | 2526 | 48.5 | 50.2 | $-2170.72 | -8.6% | $-1170.72 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4255 | 49.6 | 50.2 | $-2250.80 | -5.3% | $-1250.80 | -3.5 | done | losing for real |
| coinflip | 6339 | 50.2 | 49.9 | $-2365.08 | -3.7% | $-1365.08 | -3.0 | done | losing for real |
| always_up | 6339 | 48.5 | 49.0 | $-3503.08 | -5.5% | $-2503.08 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6339 | 50.1 | 51.2 | $-3836.59 | -6.1% | $-2836.59 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12704 | 48.2 | 48.4 | $-6168.15 |
| ETH | 13783 | 48.0 | 47.4 | $-5893.94 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
