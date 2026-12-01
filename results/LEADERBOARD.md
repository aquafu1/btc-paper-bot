# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 7:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1917 windows, 42959 settled trades, 441 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 947 | 33.7 | 35.3 | $-859.96 | -9.1% | $140.04 | -2.1 | done | losing for real |
| value_ev10 | 2210 | 38.5 | 39.1 | $-1208.97 | -5.5% | $-208.97 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4181 | 50.4 | 49.7 | $-1225.79 | -2.9% | $-225.79 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3494 | 51.2 | 50.9 | $-1409.94 | -4.0% | $-409.94 | -2.4 | done | losing for real |
| value_ev5 | 3297 | 40.5 | 41.0 | $-1696.02 | -5.1% | $-696.02 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3494 | 48.8 | 49.1 | $-1890.77 | -5.4% | $-890.77 | -3.2 | done | losing for real |
| trend_filter | 2483 | 48.4 | 50.2 | $-2172.36 | -8.7% | $-1172.36 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4181 | 49.6 | 50.3 | $-2303.00 | -5.5% | $-1303.00 | -3.6 | done | losing for real |
| coinflip | 6224 | 50.2 | 49.9 | $-2371.25 | -3.8% | $-1371.25 | -3.0 | done | losing for real |
| always_up | 6224 | 48.4 | 49.0 | $-3634.54 | -5.8% | $-2634.54 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6224 | 50.2 | 51.2 | $-3793.59 | -6.1% | $-2793.59 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12291 | 48.1 | 48.5 | $-6577.95 |
| ETH | 13358 | 47.9 | 47.5 | $-6404.01 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
