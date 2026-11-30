# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 2:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1850 windows, 41929 settled trades, 372 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 919 | 33.7 | 35.1 | $-789.78 | -8.6% | $210.22 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4086 | 50.6 | 49.7 | $-1080.54 | -2.6% | $-80.54 | -1.7 | done | can't tell from luck |
| value_ev10 | 2154 | 38.2 | 39.0 | $-1270.55 | -5.9% | $-270.55 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3389 | 51.3 | 50.9 | $-1332.34 | -3.9% | $-332.34 | -2.3 | done | losing for real |
| value_ev5 | 3211 | 40.2 | 41.0 | $-1825.23 | -5.7% | $-825.23 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3389 | 48.7 | 49.1 | $-1925.57 | -5.7% | $-925.57 | -3.3 | done | losing for real |
| trend_filter | 2425 | 48.3 | 50.2 | $-2206.31 | -9.1% | $-1206.31 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4086 | 49.4 | 50.3 | $-2410.77 | -5.9% | $-1410.77 | -3.8 | done | losing for real |
| coinflip | 6090 | 50.1 | 49.9 | $-2428.93 | -4.0% | $-1428.93 | -3.1 | done | losing for real |
| always_up | 6090 | 48.4 | 49.0 | $-3585.18 | -5.9% | $-2585.18 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6090 | 50.1 | 51.2 | $-3824.60 | -6.3% | $-2824.60 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11802 | 47.9 | 48.5 | $-6658.75 |
| ETH | 12817 | 47.9 | 47.4 | $-6436.81 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
