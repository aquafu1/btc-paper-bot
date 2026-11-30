# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 7:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1821 windows, 41562 settled trades, 447 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 916 | 33.6 | 35.1 | $-817.44 | -8.9% | $182.56 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4051 | 50.7 | 49.8 | $-1042.66 | -2.6% | $-42.66 | -1.6 | done | can't tell from luck |
| value_ev10 | 2138 | 38.0 | 38.9 | $-1331.25 | -6.2% | $-331.25 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3360 | 51.2 | 50.9 | $-1381.61 | -4.1% | $-381.61 | -2.4 | done | losing for real |
| value_ev5 | 3178 | 40.1 | 40.9 | $-1847.87 | -5.8% | $-847.87 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3360 | 48.8 | 49.1 | $-1889.11 | -5.6% | $-889.11 | -3.2 | done | losing for real |
| trend_filter | 2409 | 48.4 | 50.2 | $-2186.66 | -9.1% | $-1186.66 | -4.6 | done | losing for real |
| coinflip | 6033 | 50.2 | 49.8 | $-2348.44 | -3.9% | $-1348.44 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4051 | 49.3 | 50.2 | $-2434.21 | -6.0% | $-1434.21 | -3.9 | done | losing for real |
| always_up | 6033 | 48.4 | 49.0 | $-3581.02 | -5.9% | $-2581.02 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6033 | 50.1 | 51.2 | $-3818.06 | -6.3% | $-2818.06 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11625 | 47.9 | 48.4 | $-6705.14 |
| ETH | 12627 | 47.8 | 47.4 | $-6388.96 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
