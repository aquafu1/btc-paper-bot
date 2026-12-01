# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 10:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1931 windows, 43178 settled trades, 426 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 961 | 33.8 | 35.3 | $-843.16 | -8.8% | $156.84 | -2.1 | done | losing for real |
| value_ev10 | 2226 | 38.5 | 39.1 | $-1212.17 | -5.4% | $-212.17 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4201 | 50.4 | 49.7 | $-1269.49 | -3.0% | $-269.49 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3510 | 51.1 | 50.9 | $-1457.23 | -4.2% | $-457.23 | -2.5 | done | losing for real |
| value_ev5 | 3318 | 40.5 | 41.0 | $-1706.44 | -5.1% | $-706.44 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3510 | 48.9 | 49.1 | $-1882.98 | -5.4% | $-882.98 | -3.2 | done | losing for real |
| trend_filter | 2495 | 48.5 | 50.2 | $-2184.35 | -8.8% | $-1184.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4201 | 49.6 | 50.3 | $-2258.92 | -5.4% | $-1258.92 | -3.5 | done | losing for real |
| coinflip | 6252 | 50.3 | 49.9 | $-2314.98 | -3.7% | $-1314.98 | -2.9 | done | losing for real |
| always_up | 6252 | 48.5 | 49.0 | $-3560.87 | -5.7% | $-2560.87 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6252 | 50.2 | 51.2 | $-3803.76 | -6.1% | $-2803.76 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12401 | 48.1 | 48.5 | $-6552.73 |
| ETH | 13467 | 48.0 | 47.4 | $-6357.39 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
