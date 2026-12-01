# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 8:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1920 windows, 43001 settled trades, 437 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 952 | 33.9 | 35.3 | $-796.99 | -8.4% | $203.01 | -2.0 | done | can't tell from luck |
| value_ev10 | 2215 | 38.6 | 39.1 | $-1146.00 | -5.2% | $-146.00 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4185 | 50.4 | 49.7 | $-1206.71 | -2.9% | $-206.71 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3494 | 51.2 | 50.9 | $-1409.94 | -4.0% | $-409.94 | -2.4 | done | losing for real |
| value_ev5 | 3303 | 40.6 | 41.0 | $-1643.05 | -5.0% | $-643.05 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3494 | 48.8 | 49.1 | $-1890.77 | -5.4% | $-890.77 | -3.2 | done | losing for real |
| trend_filter | 2483 | 48.4 | 50.2 | $-2172.36 | -8.7% | $-1172.36 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4185 | 49.6 | 50.3 | $-2289.12 | -5.5% | $-1289.12 | -3.6 | done | losing for real |
| coinflip | 6230 | 50.3 | 49.9 | $-2330.05 | -3.7% | $-1330.05 | -3.0 | done | losing for real |
| always_up | 6230 | 48.5 | 49.0 | $-3581.57 | -5.7% | $-2581.57 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6230 | 50.2 | 51.2 | $-3799.70 | -6.1% | $-2799.70 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12311 | 48.1 | 48.5 | $-6449.89 |
| ETH | 13380 | 48.0 | 47.4 | $-6232.14 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
