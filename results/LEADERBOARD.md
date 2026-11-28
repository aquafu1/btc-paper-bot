# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 2:05 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1704 windows, 40012 settled trades, 327 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 863 | 34.0 | 35.2 | $-742.42 | -8.6% | $257.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3919 | 50.7 | 49.9 | $-1102.38 | -2.8% | $-102.38 | -1.8 | done | can't tell from luck |
| value_ev10 | 2029 | 38.2 | 39.0 | $-1197.86 | -5.9% | $-197.86 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3264 | 51.2 | 50.9 | $-1391.28 | -4.3% | $-391.28 | -2.5 | done | losing for real |
| value_ev5 | 3026 | 40.2 | 41.0 | $-1725.95 | -5.7% | $-725.95 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3264 | 48.8 | 49.2 | $-1852.24 | -5.7% | $-852.24 | -3.2 | done | losing for real |
| trend_filter | 2331 | 48.3 | 50.4 | $-2181.25 | -9.4% | $-1181.25 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3919 | 49.3 | 50.2 | $-2326.73 | -5.9% | $-1326.73 | -3.8 | done | losing for real |
| coinflip | 5799 | 50.0 | 49.9 | $-2461.27 | -4.2% | $-1461.27 | -3.2 | done | losing for real |
| always_up | 5799 | 48.3 | 49.0 | $-3539.77 | -6.1% | $-2539.77 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5799 | 50.2 | 51.3 | $-3585.55 | -6.2% | $-2585.55 | -4.8 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10891 | 47.9 | 48.5 | $-6251.95 |
| ETH | 11811 | 47.9 | 47.6 | $-6270.52 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
