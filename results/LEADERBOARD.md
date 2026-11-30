# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 7:00 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1868 windows, 42204 settled trades, 392 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 926 | 33.7 | 35.2 | $-813.40 | -8.8% | $186.60 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4107 | 50.6 | 49.7 | $-1135.79 | -2.8% | $-135.79 | -1.8 | done | can't tell from luck |
| value_ev10 | 2173 | 38.2 | 39.0 | $-1284.63 | -5.9% | $-284.63 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3417 | 51.2 | 50.9 | $-1362.41 | -4.0% | $-362.41 | -2.4 | done | losing for real |
| value_ev5 | 3238 | 40.2 | 41.0 | $-1856.25 | -5.7% | $-856.25 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3417 | 48.8 | 49.1 | $-1901.06 | -5.6% | $-901.06 | -3.2 | done | losing for real |
| trend_filter | 2441 | 48.4 | 50.2 | $-2152.44 | -8.8% | $-1152.44 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4107 | 49.4 | 50.3 | $-2346.54 | -5.7% | $-1346.54 | -3.7 | done | losing for real |
| coinflip | 6126 | 50.1 | 49.9 | $-2450.24 | -4.0% | $-1450.24 | -3.1 | done | losing for real |
| always_up | 6126 | 48.4 | 49.0 | $-3571.00 | -5.8% | $-2571.00 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6126 | 50.2 | 51.2 | $-3727.64 | -6.1% | $-2727.64 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11931 | 48.0 | 48.5 | $-6691.85 |
| ETH | 12963 | 47.9 | 47.4 | $-6325.33 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
