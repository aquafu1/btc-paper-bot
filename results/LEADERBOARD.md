# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 4:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1906 windows, 42783 settled trades, 425 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 945 | 33.7 | 35.2 | $-858.40 | -9.1% | $141.60 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4163 | 50.4 | 49.7 | $-1248.69 | -3.0% | $-248.69 | -1.9 | done | can't tell from luck |
| value_ev10 | 2202 | 38.3 | 39.0 | $-1261.79 | -5.7% | $-261.79 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3474 | 51.1 | 50.9 | $-1464.33 | -4.2% | $-464.33 | -2.5 | done | losing for real |
| value_ev5 | 3283 | 40.4 | 41.0 | $-1752.58 | -5.3% | $-752.58 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3474 | 48.9 | 49.1 | $-1834.64 | -5.3% | $-834.64 | -3.1 | done | losing for real |
| trend_filter | 2473 | 48.5 | 50.2 | $-2135.07 | -8.6% | $-1135.07 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4163 | 49.6 | 50.3 | $-2284.09 | -5.5% | $-1284.09 | -3.6 | done | losing for real |
| coinflip | 6202 | 50.3 | 49.9 | $-2338.83 | -3.8% | $-1338.83 | -3.0 | done | losing for real |
| always_up | 6202 | 48.4 | 49.0 | $-3636.76 | -5.9% | $-2636.76 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6202 | 50.2 | 51.2 | $-3777.13 | -6.1% | $-2777.13 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12210 | 48.0 | 48.5 | $-6609.91 |
| ETH | 13263 | 47.9 | 47.4 | $-6398.19 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
