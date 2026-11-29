# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:00 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1760 windows, 40652 settled trades, 356 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 890 | 33.7 | 35.2 | $-795.64 | -8.9% | $204.36 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 3961 | 50.7 | 49.9 | $-1104.83 | -2.8% | $-104.83 | -1.7 | done | can't tell from luck |
| value_ev10 | 2086 | 38.0 | 39.0 | $-1318.77 | -6.3% | $-318.77 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3285 | 51.1 | 50.9 | $-1457.25 | -4.4% | $-457.25 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3285 | 48.9 | 49.2 | $-1795.01 | -5.5% | $-795.01 | -3.1 | done | losing for real |
| value_ev5 | 3102 | 40.1 | 41.0 | $-1812.30 | -5.8% | $-812.30 | -2.8 | done | losing for real |
| trend_filter | 2352 | 48.3 | 50.3 | $-2160.52 | -9.2% | $-1160.52 | -4.6 | done | losing for real |
| coinflip | 5910 | 50.2 | 49.9 | $-2331.20 | -3.9% | $-1331.20 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3961 | 49.3 | 50.2 | $-2334.90 | -5.9% | $-1334.90 | -3.7 | done | losing for real |
| always_up | 5910 | 48.3 | 49.0 | $-3612.16 | -6.1% | $-2612.16 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5910 | 50.2 | 51.3 | $-3734.39 | -6.3% | $-2734.39 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11188 | 47.9 | 48.5 | $-6379.85 |
| ETH | 12154 | 47.8 | 47.5 | $-6492.89 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
