# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 11:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1983 windows, 43930 settled trades, 402 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 1000 | 34.5 | 35.3 | $-679.58 | -6.8% | $320.42 | -1.6 | done | can't tell from luck |
| value_ev10 | 2292 | 39.0 | 39.0 | $-919.00 | -4.0% | $81.00 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4268 | 50.5 | 49.7 | $-1209.33 | -2.8% | $-209.33 | -1.8 | done | can't tell from luck |
| value_ev5 | 3394 | 40.8 | 41.0 | $-1453.04 | -4.3% | $-453.04 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3554 | 51.1 | 50.8 | $-1477.78 | -4.2% | $-477.78 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3554 | 48.9 | 49.1 | $-1876.91 | -5.3% | $-876.91 | -3.1 | done | losing for real |
| trend_filter | 2532 | 48.4 | 50.2 | $-2197.51 | -8.7% | $-1197.51 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4268 | 49.5 | 50.2 | $-2280.68 | -5.3% | $-1280.68 | -3.5 | done | losing for real |
| coinflip | 6356 | 50.2 | 49.9 | $-2400.40 | -3.8% | $-1400.40 | -3.0 | done | losing for real |
| always_up | 6356 | 48.5 | 49.0 | $-3531.99 | -5.6% | $-2531.99 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6356 | 50.1 | 51.2 | $-3882.03 | -6.1% | $-2882.03 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12775 | 48.1 | 48.4 | $-6217.61 |
| ETH | 13845 | 48.0 | 47.4 | $-6106.40 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
