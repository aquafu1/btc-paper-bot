# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 8:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1970 windows, 43734 settled trades, 388 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 990 | 34.5 | 35.3 | $-656.74 | -6.6% | $343.26 | -1.6 | done | can't tell from luck |
| value_ev10 | 2275 | 39.0 | 39.0 | $-887.22 | -3.9% | $112.78 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4248 | 50.4 | 49.7 | $-1227.53 | -2.9% | $-227.53 | -1.9 | done | can't tell from luck |
| value_ev5 | 3377 | 40.8 | 41.0 | $-1421.26 | -4.2% | $-421.26 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3540 | 51.1 | 50.9 | $-1507.67 | -4.3% | $-507.67 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3540 | 48.9 | 49.1 | $-1836.67 | -5.2% | $-836.67 | -3.1 | done | losing for real |
| trend_filter | 2523 | 48.5 | 50.2 | $-2140.72 | -8.5% | $-1140.72 | -4.3 | done | losing for real |
| momentum_15m_0.10pct | 4248 | 49.6 | 50.2 | $-2234.14 | -5.3% | $-1234.14 | -3.5 | done | losing for real |
| coinflip | 6331 | 50.3 | 49.9 | $-2332.20 | -3.7% | $-1332.20 | -2.9 | done | losing for real |
| always_up | 6331 | 48.5 | 49.0 | $-3531.05 | -5.6% | $-2531.05 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6331 | 50.2 | 51.2 | $-3819.49 | -6.0% | $-2819.49 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12673 | 48.2 | 48.4 | $-6141.61 |
| ETH | 13751 | 48.1 | 47.4 | $-5868.86 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
