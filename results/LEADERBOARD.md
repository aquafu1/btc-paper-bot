# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 8:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1875 windows, 42313 settled trades, 400 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 929 | 33.7 | 35.2 | $-817.24 | -8.8% | $182.76 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4116 | 50.5 | 49.7 | $-1178.43 | -2.9% | $-178.43 | -1.8 | done | can't tell from luck |
| value_ev10 | 2176 | 38.2 | 39.0 | $-1288.48 | -5.9% | $-288.48 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3429 | 51.3 | 50.9 | $-1341.89 | -3.9% | $-341.89 | -2.3 | done | losing for real |
| value_ev5 | 3247 | 40.3 | 41.0 | $-1820.54 | -5.6% | $-820.54 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3429 | 48.7 | 49.1 | $-1930.31 | -5.6% | $-930.31 | -3.3 | done | losing for real |
| trend_filter | 2448 | 48.4 | 50.2 | $-2151.19 | -8.8% | $-1151.19 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4116 | 49.5 | 50.3 | $-2319.78 | -5.6% | $-1319.78 | -3.7 | done | losing for real |
| coinflip | 6141 | 50.1 | 49.9 | $-2465.54 | -4.0% | $-1465.54 | -3.2 | done | losing for real |
| always_up | 6141 | 48.5 | 49.0 | $-3550.80 | -5.8% | $-2550.80 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6141 | 50.3 | 51.2 | $-3698.50 | -6.0% | $-2698.50 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11979 | 48.0 | 48.5 | $-6648.83 |
| ETH | 13024 | 47.9 | 47.4 | $-6329.65 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
