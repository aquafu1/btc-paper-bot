# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 12:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1889 windows, 42502 settled trades, 392 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 934 | 33.6 | 35.2 | $-846.52 | -9.1% | $153.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4140 | 50.5 | 49.7 | $-1156.64 | -2.8% | $-156.64 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3443 | 51.4 | 50.9 | $-1267.33 | -3.7% | $-267.33 | -2.2 | done | losing for real |
| value_ev10 | 2183 | 38.2 | 39.0 | $-1294.05 | -5.9% | $-294.05 | -2.3 | done | losing for real |
| value_ev5 | 3259 | 40.3 | 41.0 | $-1813.64 | -5.6% | $-813.64 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3443 | 48.6 | 49.1 | $-2013.58 | -5.8% | $-1013.58 | -3.4 | done | losing for real |
| trend_filter | 2456 | 48.3 | 50.2 | $-2231.19 | -9.1% | $-1231.19 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4140 | 49.5 | 50.3 | $-2348.85 | -5.7% | $-1348.85 | -3.7 | done | losing for real |
| coinflip | 6168 | 50.2 | 49.9 | $-2400.58 | -3.9% | $-1400.58 | -3.1 | done | losing for real |
| always_up | 6168 | 48.5 | 49.0 | $-3564.92 | -5.8% | $-2564.92 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6168 | 50.2 | 51.2 | $-3784.94 | -6.1% | $-2784.94 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12078 | 48.0 | 48.5 | $-6720.28 |
| ETH | 13114 | 47.9 | 47.4 | $-6417.73 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
