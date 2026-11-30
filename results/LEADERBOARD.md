# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 4:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1905 windows, 42775 settled trades, 420 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 945 | 33.7 | 35.2 | $-858.40 | -9.1% | $141.60 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4162 | 50.4 | 49.7 | $-1238.69 | -3.0% | $-238.69 | -1.9 | done | can't tell from luck |
| value_ev10 | 2202 | 38.3 | 39.0 | $-1261.79 | -5.7% | $-261.79 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3473 | 51.1 | 50.9 | $-1454.33 | -4.2% | $-454.33 | -2.5 | done | losing for real |
| value_ev5 | 3283 | 40.4 | 41.0 | $-1752.58 | -5.3% | $-752.58 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3473 | 48.9 | 49.1 | $-1844.93 | -5.3% | $-844.93 | -3.1 | done | losing for real |
| trend_filter | 2472 | 48.5 | 50.2 | $-2145.36 | -8.7% | $-1145.36 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4162 | 49.6 | 50.3 | $-2294.38 | -5.5% | $-1294.38 | -3.6 | done | losing for real |
| coinflip | 6201 | 50.2 | 49.9 | $-2349.13 | -3.8% | $-1349.13 | -3.0 | done | losing for real |
| always_up | 6201 | 48.4 | 49.0 | $-3647.06 | -5.9% | $-2647.06 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6201 | 50.2 | 51.2 | $-3787.42 | -6.1% | $-2787.42 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12202 | 48.0 | 48.5 | $-6651.66 |
| ETH | 13263 | 47.9 | 47.4 | $-6398.19 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
