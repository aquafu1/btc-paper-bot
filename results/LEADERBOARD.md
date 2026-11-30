# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 7:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1820 windows, 41540 settled trades, 451 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 916 | 33.6 | 35.1 | $-817.44 | -8.9% | $182.56 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4049 | 50.7 | 49.8 | $-1022.66 | -2.5% | $-22.66 | -1.6 | done | can't tell from luck |
| value_ev10 | 2137 | 38.0 | 38.9 | $-1352.60 | -6.3% | $-352.60 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3358 | 51.3 | 50.9 | $-1361.61 | -4.1% | $-361.61 | -2.4 | done | losing for real |
| value_ev5 | 3177 | 40.0 | 40.9 | $-1869.21 | -5.9% | $-869.21 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3358 | 48.7 | 49.1 | $-1921.19 | -5.7% | $-921.19 | -3.3 | done | losing for real |
| trend_filter | 2406 | 48.3 | 50.2 | $-2226.83 | -9.3% | $-1226.83 | -4.7 | done | losing for real |
| coinflip | 6030 | 50.2 | 49.8 | $-2339.17 | -3.9% | $-1339.17 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4049 | 49.3 | 50.3 | $-2466.29 | -6.1% | $-1466.29 | -3.9 | done | losing for real |
| always_up | 6030 | 48.4 | 49.0 | $-3621.19 | -6.0% | $-2621.19 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6030 | 50.1 | 51.2 | $-3858.22 | -6.4% | $-2858.22 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11621 | 47.9 | 48.4 | $-6719.42 |
| ETH | 12609 | 47.8 | 47.4 | $-6552.74 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
