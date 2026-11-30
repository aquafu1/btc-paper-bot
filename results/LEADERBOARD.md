# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 4:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1907 windows, 42802 settled trades, 415 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 945 | 33.7 | 35.2 | $-858.40 | -9.1% | $141.60 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4165 | 50.4 | 49.7 | $-1216.04 | -2.9% | $-216.04 | -1.9 | done | can't tell from luck |
| value_ev10 | 2204 | 38.3 | 39.1 | $-1256.14 | -5.7% | $-256.14 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3476 | 51.2 | 50.9 | $-1431.68 | -4.1% | $-431.68 | -2.5 | done | losing for real |
| value_ev5 | 3285 | 40.4 | 41.0 | $-1746.93 | -5.3% | $-746.93 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3476 | 48.8 | 49.1 | $-1854.64 | -5.3% | $-854.64 | -3.1 | done | losing for real |
| trend_filter | 2474 | 48.5 | 50.2 | $-2145.07 | -8.7% | $-1145.07 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4165 | 49.6 | 50.3 | $-2304.09 | -5.5% | $-1304.09 | -3.6 | done | losing for real |
| coinflip | 6204 | 50.2 | 49.9 | $-2358.83 | -3.8% | $-1358.83 | -3.0 | done | losing for real |
| always_up | 6204 | 48.4 | 49.0 | $-3656.76 | -5.9% | $-2656.76 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6204 | 50.2 | 51.2 | $-3771.47 | -6.1% | $-2771.47 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12219 | 48.0 | 48.5 | $-6571.63 |
| ETH | 13273 | 47.9 | 47.4 | $-6444.21 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
