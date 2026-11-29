# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 12:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1795 windows, 41165 settled trades, 362 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 905 | 33.7 | 35.2 | $-791.57 | -8.7% | $208.43 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4015 | 50.7 | 49.8 | $-1069.15 | -2.7% | $-69.15 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3323 | 51.3 | 50.9 | $-1321.03 | -4.0% | $-321.03 | -2.3 | done | losing for real |
| value_ev10 | 2116 | 37.9 | 39.0 | $-1361.31 | -6.4% | $-361.31 | -2.4 | done | losing for real |
| value_ev5 | 3149 | 40.0 | 40.9 | $-1893.36 | -6.0% | $-893.36 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3323 | 48.7 | 49.2 | $-1938.22 | -5.8% | $-938.22 | -3.3 | done | losing for real |
| trend_filter | 2376 | 48.1 | 50.2 | $-2265.11 | -9.5% | $-1265.11 | -4.8 | done | losing for real |
| coinflip | 5981 | 50.2 | 49.8 | $-2320.31 | -3.9% | $-1320.31 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4015 | 49.3 | 50.2 | $-2392.43 | -6.0% | $-1392.43 | -3.8 | done | losing for real |
| always_up | 5981 | 48.4 | 49.0 | $-3544.90 | -5.9% | $-2544.90 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5981 | 50.1 | 51.2 | $-3822.10 | -6.4% | $-2822.10 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11434 | 47.9 | 48.4 | $-6571.45 |
| ETH | 12421 | 47.8 | 47.4 | $-6563.79 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
