# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 1:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1894 windows, 42580 settled trades, 398 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 936 | 33.5 | 35.2 | $-866.52 | -9.3% | $133.48 | -2.2 | done | losing for real |
| reversal_15m_0.10pct | 4147 | 50.5 | 49.7 | $-1190.77 | -2.9% | $-190.77 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3451 | 51.3 | 50.9 | $-1297.01 | -3.8% | $-297.01 | -2.3 | done | losing for real |
| value_ev10 | 2188 | 38.2 | 39.0 | $-1298.05 | -5.9% | $-298.05 | -2.3 | done | losing for real |
| value_ev5 | 3265 | 40.3 | 41.0 | $-1808.13 | -5.5% | $-808.13 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3451 | 48.7 | 49.1 | $-1992.49 | -5.8% | $-992.49 | -3.4 | done | losing for real |
| trend_filter | 2461 | 48.3 | 50.2 | $-2216.27 | -9.0% | $-1216.27 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4147 | 49.5 | 50.3 | $-2317.22 | -5.6% | $-1317.22 | -3.6 | done | losing for real |
| coinflip | 6178 | 50.2 | 49.9 | $-2369.31 | -3.8% | $-1369.31 | -3.0 | done | losing for real |
| always_up | 6178 | 48.4 | 49.0 | $-3629.05 | -5.9% | $-2629.05 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6178 | 50.2 | 51.2 | $-3768.86 | -6.1% | $-2768.86 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12115 | 48.0 | 48.5 | $-6711.98 |
| ETH | 13155 | 47.9 | 47.4 | $-6457.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
