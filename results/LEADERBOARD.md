# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 12:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1792 windows, 41114 settled trades, 364 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 903 | 33.7 | 35.2 | $-796.42 | -8.8% | $203.58 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4009 | 50.7 | 49.8 | $-1024.48 | -2.6% | $-24.48 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3320 | 51.2 | 50.9 | $-1354.88 | -4.1% | $-354.88 | -2.4 | done | losing for real |
| value_ev10 | 2113 | 37.9 | 39.0 | $-1356.16 | -6.4% | $-356.16 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3320 | 48.8 | 49.2 | $-1908.22 | -5.7% | $-908.22 | -3.3 | done | losing for real |
| value_ev5 | 3143 | 39.9 | 40.9 | $-1925.30 | -6.1% | $-925.30 | -2.9 | done | losing for real |
| trend_filter | 2375 | 48.2 | 50.3 | $-2255.11 | -9.5% | $-1255.11 | -4.7 | done | losing for real |
| coinflip | 5974 | 50.2 | 49.8 | $-2332.29 | -3.9% | $-1332.29 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4009 | 49.3 | 50.2 | $-2441.00 | -6.1% | $-1441.00 | -3.9 | done | losing for real |
| always_up | 5974 | 48.4 | 49.0 | $-3608.32 | -6.0% | $-2608.32 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5974 | 50.1 | 51.2 | $-3885.51 | -6.5% | $-2885.51 | -5.2 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11416 | 47.8 | 48.4 | $-6651.33 |
| ETH | 12388 | 47.7 | 47.4 | $-6652.13 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
