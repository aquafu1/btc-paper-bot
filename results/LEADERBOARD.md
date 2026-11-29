# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 12:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1746 windows, 40473 settled trades, 321 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 884 | 33.7 | 35.2 | $-783.62 | -8.9% | $216.38 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 3947 | 50.7 | 49.9 | $-1095.49 | -2.8% | $-95.49 | -1.7 | done | can't tell from luck |
| value_ev10 | 2073 | 37.9 | 39.0 | $-1368.65 | -6.6% | $-368.65 | -2.5 | done | losing for real |
| reversal_60m_0.30pct | 3274 | 51.2 | 50.9 | $-1408.36 | -4.3% | $-408.36 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3274 | 48.8 | 49.2 | $-1863.39 | -5.7% | $-863.39 | -3.2 | done | losing for real |
| value_ev5 | 3082 | 39.9 | 40.9 | $-1899.31 | -6.2% | $-899.31 | -2.9 | done | losing for real |
| trend_filter | 2346 | 48.3 | 50.3 | $-2168.09 | -9.2% | $-1168.09 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3947 | 49.3 | 50.2 | $-2352.55 | -6.0% | $-1352.55 | -3.8 | done | losing for real |
| coinflip | 5882 | 50.1 | 49.8 | $-2411.74 | -4.1% | $-1411.74 | -3.2 | done | losing for real |
| always_up | 5882 | 48.4 | 49.0 | $-3480.74 | -5.9% | $-2480.74 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5882 | 50.2 | 51.3 | $-3734.86 | -6.3% | $-2734.86 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11107 | 47.9 | 48.5 | $-6453.34 |
| ETH | 12056 | 47.8 | 47.5 | $-6529.23 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
