# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 12:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1891 windows, 42540 settled trades, 390 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 935 | 33.6 | 35.2 | $-856.52 | -9.2% | $143.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4144 | 50.5 | 49.7 | $-1196.64 | -2.9% | $-196.64 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3446 | 51.4 | 50.9 | $-1282.88 | -3.7% | $-282.88 | -2.2 | done | losing for real |
| value_ev10 | 2186 | 38.2 | 39.0 | $-1302.68 | -6.0% | $-302.68 | -2.3 | done | losing for real |
| value_ev5 | 3262 | 40.3 | 41.0 | $-1822.26 | -5.6% | $-822.26 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3446 | 48.6 | 49.1 | $-2003.30 | -5.8% | $-1003.30 | -3.4 | done | losing for real |
| trend_filter | 2458 | 48.3 | 50.2 | $-2210.91 | -9.0% | $-1210.91 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4144 | 49.5 | 50.3 | $-2311.85 | -5.6% | $-1311.85 | -3.6 | done | losing for real |
| coinflip | 6173 | 50.2 | 49.9 | $-2373.58 | -3.8% | $-1373.58 | -3.0 | done | losing for real |
| always_up | 6173 | 48.4 | 49.0 | $-3614.92 | -5.9% | $-2614.92 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6173 | 50.2 | 51.2 | $-3743.49 | -6.1% | $-2743.49 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12101 | 48.0 | 48.5 | $-6702.85 |
| ETH | 13129 | 47.9 | 47.4 | $-6431.96 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
