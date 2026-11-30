# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 3:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1854 windows, 41987 settled trades, 362 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 920 | 33.7 | 35.1 | $-799.78 | -8.7% | $200.22 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4091 | 50.6 | 49.7 | $-1096.77 | -2.7% | $-96.77 | -1.7 | done | can't tell from luck |
| value_ev10 | 2158 | 38.1 | 39.0 | $-1288.96 | -6.0% | $-288.96 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3395 | 51.3 | 50.9 | $-1358.58 | -4.0% | $-358.58 | -2.4 | done | losing for real |
| value_ev5 | 3215 | 40.2 | 41.0 | $-1843.64 | -5.7% | $-843.64 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3395 | 48.7 | 49.1 | $-1900.73 | -5.6% | $-900.73 | -3.2 | done | losing for real |
| trend_filter | 2428 | 48.4 | 50.2 | $-2188.39 | -9.0% | $-1188.39 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4091 | 49.4 | 50.3 | $-2391.27 | -5.8% | $-1391.27 | -3.8 | done | losing for real |
| coinflip | 6098 | 50.1 | 49.9 | $-2472.01 | -4.1% | $-1472.01 | -3.2 | done | losing for real |
| always_up | 6098 | 48.4 | 49.0 | $-3612.64 | -5.9% | $-2612.64 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6098 | 50.1 | 51.2 | $-3820.74 | -6.3% | $-2820.74 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11828 | 47.9 | 48.5 | $-6717.86 |
| ETH | 12849 | 47.8 | 47.4 | $-6471.43 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
