# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 10:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1930 windows, 43168 settled trades, 420 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 960 | 33.9 | 35.3 | $-833.16 | -8.7% | $166.84 | -2.1 | done | losing for real |
| value_ev10 | 2225 | 38.5 | 39.1 | $-1202.17 | -5.4% | $-202.17 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4200 | 50.4 | 49.7 | $-1259.49 | -3.0% | $-259.49 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3509 | 51.1 | 50.9 | $-1463.29 | -4.2% | $-463.29 | -2.5 | done | losing for real |
| value_ev5 | 3317 | 40.5 | 41.0 | $-1696.44 | -5.1% | $-696.44 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3509 | 48.9 | 49.1 | $-1872.98 | -5.3% | $-872.98 | -3.1 | done | losing for real |
| trend_filter | 2495 | 48.5 | 50.2 | $-2184.35 | -8.8% | $-1184.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4200 | 49.6 | 50.3 | $-2264.99 | -5.4% | $-1264.99 | -3.5 | done | losing for real |
| coinflip | 6251 | 50.3 | 49.9 | $-2321.05 | -3.7% | $-1321.05 | -2.9 | done | losing for real |
| always_up | 6251 | 48.5 | 49.0 | $-3550.87 | -5.7% | $-2550.87 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6251 | 50.2 | 51.2 | $-3809.83 | -6.1% | $-2809.83 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12401 | 48.1 | 48.5 | $-6552.73 |
| ETH | 13457 | 48.0 | 47.4 | $-6321.66 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
