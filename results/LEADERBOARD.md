# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 9:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1828 windows, 41653 settled trades, 444 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4061 | 50.7 | 49.7 | $-1074.79 | -2.6% | $-74.79 | -1.7 | done | can't tell from luck |
| value_ev10 | 2141 | 38.1 | 38.9 | $-1287.13 | -6.0% | $-287.13 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3368 | 51.3 | 50.9 | $-1316.45 | -3.9% | $-316.45 | -2.3 | done | losing for real |
| value_ev5 | 3185 | 40.1 | 40.9 | $-1828.40 | -5.7% | $-828.40 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3368 | 48.7 | 49.1 | $-1936.95 | -5.8% | $-936.95 | -3.3 | done | losing for real |
| trend_filter | 2414 | 48.3 | 50.2 | $-2204.49 | -9.1% | $-1204.49 | -4.6 | done | losing for real |
| coinflip | 6046 | 50.2 | 49.8 | $-2299.09 | -3.8% | $-1299.09 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4061 | 49.3 | 50.3 | $-2402.50 | -5.9% | $-1402.50 | -3.8 | done | losing for real |
| always_up | 6046 | 48.4 | 49.0 | $-3542.30 | -5.9% | $-2542.30 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6046 | 50.1 | 51.2 | $-3787.89 | -6.3% | $-2787.89 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11673 | 47.9 | 48.4 | $-6541.44 |
| ETH | 12670 | 47.9 | 47.4 | $-6349.59 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
