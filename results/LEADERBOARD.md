# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 4:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1859 windows, 42072 settled trades, 379 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 922 | 33.7 | 35.1 | $-790.57 | -8.6% | $209.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4098 | 50.6 | 49.7 | $-1079.33 | -2.6% | $-79.33 | -1.7 | done | can't tell from luck |
| value_ev10 | 2163 | 38.2 | 39.0 | $-1240.90 | -5.7% | $-240.90 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3404 | 51.3 | 50.9 | $-1338.16 | -3.9% | $-338.16 | -2.3 | done | losing for real |
| value_ev5 | 3224 | 40.2 | 41.0 | $-1815.29 | -5.6% | $-815.29 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3404 | 48.7 | 49.1 | $-1904.97 | -5.6% | $-904.97 | -3.2 | done | losing for real |
| trend_filter | 2435 | 48.3 | 50.2 | $-2208.88 | -9.1% | $-1208.88 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4098 | 49.4 | 50.3 | $-2389.16 | -5.8% | $-1389.16 | -3.8 | done | losing for real |
| coinflip | 6108 | 50.1 | 49.9 | $-2493.54 | -4.1% | $-1493.54 | -3.2 | done | losing for real |
| always_up | 6108 | 48.4 | 49.0 | $-3559.34 | -5.8% | $-2559.34 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6108 | 50.1 | 51.2 | $-3848.63 | -6.3% | $-2848.63 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11870 | 47.9 | 48.5 | $-6698.91 |
| ETH | 12892 | 47.8 | 47.4 | $-6385.63 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
