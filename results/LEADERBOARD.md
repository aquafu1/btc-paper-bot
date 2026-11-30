# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1827 windows, 41641 settled trades, 449 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4059 | 50.7 | 49.7 | $-1054.79 | -2.6% | $-54.79 | -1.6 | done | can't tell from luck |
| value_ev10 | 2141 | 38.1 | 38.9 | $-1287.13 | -6.0% | $-287.13 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3368 | 51.3 | 50.9 | $-1316.45 | -3.9% | $-316.45 | -2.3 | done | losing for real |
| value_ev5 | 3183 | 40.1 | 40.9 | $-1808.40 | -5.7% | $-808.40 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3368 | 48.7 | 49.1 | $-1936.95 | -5.8% | $-936.95 | -3.3 | done | losing for real |
| trend_filter | 2414 | 48.3 | 50.2 | $-2204.49 | -9.1% | $-1204.49 | -4.6 | done | losing for real |
| coinflip | 6044 | 50.2 | 49.8 | $-2295.69 | -3.8% | $-1295.69 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4059 | 49.3 | 50.2 | $-2414.92 | -5.9% | $-1414.92 | -3.8 | done | losing for real |
| always_up | 6044 | 48.4 | 49.0 | $-3554.71 | -5.9% | $-2554.71 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6044 | 50.1 | 51.2 | $-3800.31 | -6.3% | $-2800.31 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11667 | 47.9 | 48.4 | $-6547.85 |
| ETH | 12664 | 47.9 | 47.4 | $-6337.03 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
