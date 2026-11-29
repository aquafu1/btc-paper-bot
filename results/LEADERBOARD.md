# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 3:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1807 windows, 41322 settled trades, 402 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 910 | 33.5 | 35.2 | $-841.57 | -9.2% | $158.43 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4026 | 50.6 | 49.8 | $-1100.43 | -2.7% | $-100.43 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3337 | 51.3 | 50.9 | $-1310.61 | -3.9% | $-310.61 | -2.3 | done | losing for real |
| value_ev10 | 2125 | 37.8 | 39.0 | $-1409.20 | -6.6% | $-409.20 | -2.5 | done | losing for real |
| value_ev5 | 3161 | 39.9 | 40.9 | $-1948.12 | -6.2% | $-948.12 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3337 | 48.7 | 49.2 | $-1975.85 | -5.9% | $-975.85 | -3.4 | done | losing for real |
| trend_filter | 2388 | 48.2 | 50.3 | $-2249.95 | -9.4% | $-1249.95 | -4.7 | done | losing for real |
| coinflip | 6004 | 50.2 | 49.8 | $-2325.57 | -3.9% | $-1325.57 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4026 | 49.4 | 50.2 | $-2378.24 | -5.9% | $-1378.24 | -3.8 | done | losing for real |
| always_up | 6004 | 48.3 | 49.0 | $-3671.19 | -6.1% | $-2671.19 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6004 | 50.1 | 51.2 | $-3825.18 | -6.4% | $-2825.18 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11519 | 47.8 | 48.4 | $-6804.84 |
| ETH | 12493 | 47.8 | 47.4 | $-6646.85 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
