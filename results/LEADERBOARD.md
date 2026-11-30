# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 3:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1902 windows, 42713 settled trades, 406 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 941 | 33.7 | 35.2 | $-838.30 | -8.9% | $161.70 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4156 | 50.4 | 49.7 | $-1233.04 | -3.0% | $-233.04 | -1.9 | done | can't tell from luck |
| value_ev10 | 2196 | 38.3 | 39.0 | $-1260.33 | -5.7% | $-260.33 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3467 | 51.2 | 50.9 | $-1409.28 | -4.1% | $-409.28 | -2.4 | done | losing for real |
| value_ev5 | 3277 | 40.4 | 41.0 | $-1751.12 | -5.3% | $-751.12 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3467 | 48.8 | 49.1 | $-1875.36 | -5.4% | $-875.36 | -3.2 | done | losing for real |
| trend_filter | 2468 | 48.4 | 50.2 | $-2175.89 | -8.8% | $-1175.89 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4156 | 49.6 | 50.3 | $-2285.41 | -5.5% | $-1285.41 | -3.6 | done | losing for real |
| coinflip | 6195 | 50.2 | 49.9 | $-2355.46 | -3.8% | $-1355.46 | -3.0 | done | losing for real |
| always_up | 6195 | 48.4 | 49.0 | $-3677.48 | -5.9% | $-2677.48 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6195 | 50.2 | 51.2 | $-3812.90 | -6.2% | $-2812.90 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12181 | 48.0 | 48.5 | $-6694.10 |
| ETH | 13222 | 47.9 | 47.4 | $-6396.24 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
