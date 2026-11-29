# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 12:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1744 windows, 40447 settled trades, 326 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 883 | 33.7 | 35.2 | $-773.62 | -8.8% | $226.38 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3945 | 50.7 | 49.9 | $-1093.59 | -2.8% | $-93.59 | -1.7 | done | can't tell from luck |
| value_ev10 | 2071 | 37.9 | 39.0 | $-1348.65 | -6.5% | $-348.65 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3271 | 51.1 | 50.9 | $-1414.56 | -4.3% | $-414.56 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3271 | 48.9 | 49.2 | $-1848.74 | -5.7% | $-848.74 | -3.2 | done | losing for real |
| value_ev5 | 3079 | 40.0 | 40.9 | $-1869.31 | -6.1% | $-869.31 | -2.9 | done | losing for real |
| trend_filter | 2345 | 48.3 | 50.3 | $-2173.43 | -9.3% | $-1173.43 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3945 | 49.3 | 50.2 | $-2347.90 | -6.0% | $-1347.90 | -3.8 | done | losing for real |
| coinflip | 5879 | 50.1 | 49.8 | $-2415.18 | -4.1% | $-1415.18 | -3.2 | done | losing for real |
| always_up | 5879 | 48.4 | 49.0 | $-3466.09 | -5.9% | $-2466.09 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5879 | 50.1 | 51.3 | $-3756.40 | -6.4% | $-2756.40 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11090 | 47.9 | 48.5 | $-6411.59 |
| ETH | 12047 | 47.8 | 47.5 | $-6511.63 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
