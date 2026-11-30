# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 6:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1817 windows, 41486 settled trades, 457 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 914 | 33.7 | 35.1 | $-797.44 | -8.7% | $202.56 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4046 | 50.7 | 49.7 | $-1009.26 | -2.5% | $-9.26 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3352 | 51.3 | 50.9 | $-1334.03 | -4.0% | $-334.03 | -2.3 | done | losing for real |
| value_ev10 | 2132 | 37.9 | 38.9 | $-1374.76 | -6.4% | $-374.76 | -2.4 | done | losing for real |
| value_ev5 | 3172 | 40.0 | 40.9 | $-1891.38 | -6.0% | $-891.38 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3352 | 48.7 | 49.2 | $-1954.06 | -5.8% | $-954.06 | -3.4 | done | losing for real |
| trend_filter | 2400 | 48.2 | 50.3 | $-2259.70 | -9.4% | $-1259.70 | -4.7 | done | losing for real |
| coinflip | 6024 | 50.2 | 49.8 | $-2355.97 | -3.9% | $-1355.97 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4046 | 49.3 | 50.3 | $-2481.25 | -6.1% | $-1481.25 | -3.9 | done | losing for real |
| always_up | 6024 | 48.4 | 49.0 | $-3654.06 | -6.1% | $-2654.06 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6024 | 50.1 | 51.2 | $-3891.10 | -6.5% | $-2891.10 | -5.2 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11596 | 47.8 | 48.4 | $-6791.04 |
| ETH | 12580 | 47.8 | 47.4 | $-6627.74 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
