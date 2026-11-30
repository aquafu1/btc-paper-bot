# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 7:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1821 windows, 41552 settled trades, 457 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 916 | 33.6 | 35.1 | $-817.44 | -8.9% | $182.56 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4050 | 50.7 | 49.8 | $-1032.66 | -2.5% | $-32.66 | -1.6 | done | can't tell from luck |
| value_ev10 | 2137 | 38.0 | 38.9 | $-1352.60 | -6.3% | $-352.60 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3359 | 51.2 | 50.9 | $-1371.61 | -4.1% | $-371.61 | -2.4 | done | losing for real |
| value_ev5 | 3177 | 40.0 | 40.9 | $-1869.21 | -5.9% | $-869.21 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3359 | 48.8 | 49.1 | $-1910.46 | -5.7% | $-910.46 | -3.3 | done | losing for real |
| trend_filter | 2408 | 48.3 | 50.2 | $-2208.01 | -9.2% | $-1208.01 | -4.6 | done | losing for real |
| coinflip | 6032 | 50.2 | 49.8 | $-2338.44 | -3.9% | $-1338.44 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4050 | 49.3 | 50.3 | $-2455.56 | -6.1% | $-1455.56 | -3.9 | done | losing for real |
| always_up | 6032 | 48.4 | 49.0 | $-3602.37 | -6.0% | $-2602.37 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6032 | 50.1 | 51.2 | $-3839.41 | -6.4% | $-2839.41 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11625 | 47.9 | 48.4 | $-6705.14 |
| ETH | 12617 | 47.8 | 47.4 | $-6508.39 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
