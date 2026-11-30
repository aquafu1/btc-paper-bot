# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 9:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1878 windows, 42350 settled trades, 414 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 931 | 33.7 | 35.2 | $-816.52 | -8.8% | $183.48 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4121 | 50.5 | 49.7 | $-1186.09 | -2.9% | $-186.09 | -1.8 | done | can't tell from luck |
| value_ev10 | 2179 | 38.2 | 39.0 | $-1276.15 | -5.9% | $-276.15 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3430 | 51.3 | 50.9 | $-1338.20 | -3.9% | $-338.20 | -2.3 | done | losing for real |
| value_ev5 | 3251 | 40.3 | 41.0 | $-1799.44 | -5.5% | $-799.44 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3430 | 48.7 | 49.1 | $-1940.31 | -5.7% | $-940.31 | -3.3 | done | losing for real |
| trend_filter | 2449 | 48.4 | 50.2 | $-2161.19 | -8.8% | $-1161.19 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4121 | 49.5 | 50.3 | $-2319.22 | -5.6% | $-1319.22 | -3.6 | done | losing for real |
| coinflip | 6146 | 50.1 | 49.9 | $-2462.14 | -4.0% | $-1462.14 | -3.1 | done | losing for real |
| always_up | 6146 | 48.4 | 49.0 | $-3587.11 | -5.8% | $-2587.11 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6146 | 50.2 | 51.2 | $-3716.04 | -6.0% | $-2716.04 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12003 | 48.0 | 48.5 | $-6677.60 |
| ETH | 13037 | 47.9 | 47.4 | $-6340.55 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
