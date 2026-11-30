# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 3:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1903 windows, 42733 settled trades, 413 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 942 | 33.7 | 35.2 | $-848.30 | -9.0% | $151.70 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4158 | 50.5 | 49.7 | $-1218.59 | -2.9% | $-218.59 | -1.9 | done | can't tell from luck |
| value_ev10 | 2198 | 38.3 | 39.0 | $-1260.83 | -5.7% | $-260.83 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3469 | 51.2 | 50.9 | $-1414.33 | -4.1% | $-414.33 | -2.4 | done | losing for real |
| value_ev5 | 3279 | 40.4 | 41.0 | $-1751.62 | -5.3% | $-751.62 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3469 | 48.8 | 49.1 | $-1875.86 | -5.4% | $-875.86 | -3.2 | done | losing for real |
| trend_filter | 2469 | 48.4 | 50.2 | $-2166.39 | -8.8% | $-1166.39 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4158 | 49.5 | 50.3 | $-2305.41 | -5.5% | $-1305.41 | -3.6 | done | losing for real |
| coinflip | 6197 | 50.3 | 49.9 | $-2341.01 | -3.8% | $-1341.01 | -3.0 | done | losing for real |
| always_up | 6197 | 48.4 | 49.0 | $-3677.98 | -5.9% | $-2677.98 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6197 | 50.2 | 51.2 | $-3798.45 | -6.1% | $-2798.45 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12191 | 48.0 | 48.5 | $-6638.10 |
| ETH | 13232 | 47.9 | 47.4 | $-6436.44 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
