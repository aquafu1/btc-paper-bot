# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 5:05 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1908 windows, 42825 settled trades, 420 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 946 | 33.6 | 35.2 | $-868.40 | -9.2% | $131.60 | -2.2 | done | losing for real |
| reversal_15m_0.10pct | 4166 | 50.5 | 49.7 | $-1200.54 | -2.9% | $-200.54 | -1.8 | done | can't tell from luck |
| value_ev10 | 2206 | 38.3 | 39.1 | $-1250.64 | -5.7% | $-250.64 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3479 | 51.1 | 50.9 | $-1445.71 | -4.2% | $-445.71 | -2.5 | done | losing for real |
| value_ev5 | 3287 | 40.4 | 41.0 | $-1741.43 | -5.3% | $-741.43 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3479 | 48.9 | 49.1 | $-1838.42 | -5.3% | $-838.42 | -3.1 | done | losing for real |
| trend_filter | 2475 | 48.5 | 50.2 | $-2134.35 | -8.6% | $-1134.35 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4166 | 49.5 | 50.3 | $-2314.09 | -5.6% | $-1314.09 | -3.6 | done | losing for real |
| coinflip | 6207 | 50.2 | 49.9 | $-2368.11 | -3.8% | $-1368.11 | -3.0 | done | losing for real |
| always_up | 6207 | 48.4 | 49.0 | $-3640.54 | -5.9% | $-2640.54 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6207 | 50.2 | 51.2 | $-3764.78 | -6.1% | $-2764.78 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12228 | 48.1 | 48.5 | $-6534.13 |
| ETH | 13287 | 47.9 | 47.4 | $-6448.64 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
