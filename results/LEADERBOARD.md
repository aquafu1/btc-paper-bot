# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 3:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1855 windows, 42006 settled trades, 361 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 920 | 33.7 | 35.1 | $-799.78 | -8.7% | $200.22 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4093 | 50.6 | 49.7 | $-1071.57 | -2.6% | $-71.57 | -1.7 | done | can't tell from luck |
| value_ev10 | 2159 | 38.2 | 39.0 | $-1275.84 | -5.9% | $-275.84 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3397 | 51.3 | 50.9 | $-1333.37 | -3.9% | $-333.37 | -2.3 | done | losing for real |
| value_ev5 | 3217 | 40.2 | 41.0 | $-1840.52 | -5.7% | $-840.52 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3397 | 48.7 | 49.1 | $-1920.73 | -5.7% | $-920.73 | -3.3 | done | losing for real |
| trend_filter | 2430 | 48.3 | 50.2 | $-2208.39 | -9.1% | $-1208.39 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4093 | 49.4 | 50.3 | $-2411.27 | -5.9% | $-1411.27 | -3.8 | done | losing for real |
| coinflip | 6100 | 50.1 | 49.9 | $-2469.93 | -4.0% | $-1469.93 | -3.2 | done | losing for real |
| always_up | 6100 | 48.4 | 49.0 | $-3587.44 | -5.9% | $-2587.44 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6100 | 50.1 | 51.2 | $-3840.74 | -6.3% | $-2840.74 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11838 | 47.9 | 48.5 | $-6702.23 |
| ETH | 12858 | 47.8 | 47.4 | $-6473.11 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
