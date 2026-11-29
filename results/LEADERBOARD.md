# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 5:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1812 windows, 41413 settled trades, 420 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 913 | 33.7 | 35.2 | $-787.44 | -8.6% | $212.56 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4036 | 50.7 | 49.8 | $-1016.10 | -2.5% | $-16.10 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3347 | 51.3 | 50.9 | $-1324.91 | -4.0% | $-324.91 | -2.3 | done | losing for real |
| value_ev10 | 2129 | 38.0 | 39.0 | $-1344.76 | -6.3% | $-344.76 | -2.4 | done | losing for real |
| value_ev5 | 3167 | 40.0 | 40.9 | $-1880.01 | -5.9% | $-880.01 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3347 | 48.7 | 49.2 | $-1943.46 | -5.8% | $-943.46 | -3.3 | done | losing for real |
| trend_filter | 2396 | 48.2 | 50.3 | $-2259.10 | -9.4% | $-1259.10 | -4.7 | done | losing for real |
| coinflip | 6014 | 50.2 | 49.8 | $-2335.53 | -3.9% | $-1335.53 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4036 | 49.3 | 50.3 | $-2444.48 | -6.1% | $-1444.48 | -3.9 | done | losing for real |
| always_up | 6014 | 48.3 | 49.0 | $-3685.50 | -6.1% | $-2685.50 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6014 | 50.1 | 51.2 | $-3854.33 | -6.4% | $-2854.33 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11564 | 47.8 | 48.4 | $-6742.26 |
| ETH | 12539 | 47.8 | 47.4 | $-6549.13 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
