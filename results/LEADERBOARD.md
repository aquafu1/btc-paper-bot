# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 5:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1860 windows, 42091 settled trades, 377 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 922 | 33.7 | 35.1 | $-790.57 | -8.6% | $209.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4100 | 50.6 | 49.8 | $-1099.33 | -2.7% | $-99.33 | -1.7 | done | can't tell from luck |
| value_ev10 | 2164 | 38.3 | 39.0 | $-1228.40 | -5.7% | $-228.40 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3406 | 51.2 | 50.9 | $-1358.16 | -4.0% | $-358.16 | -2.4 | done | losing for real |
| value_ev5 | 3226 | 40.2 | 41.0 | $-1791.64 | -5.6% | $-791.64 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3406 | 48.8 | 49.1 | $-1881.32 | -5.5% | $-881.32 | -3.2 | done | losing for real |
| trend_filter | 2437 | 48.3 | 50.2 | $-2185.23 | -9.0% | $-1185.23 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4100 | 49.4 | 50.3 | $-2365.51 | -5.8% | $-1365.51 | -3.7 | done | losing for real |
| coinflip | 6110 | 50.1 | 49.9 | $-2492.38 | -4.1% | $-1492.38 | -3.2 | done | losing for real |
| always_up | 6110 | 48.5 | 49.0 | $-3535.69 | -5.8% | $-2535.69 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6110 | 50.1 | 51.2 | $-3824.99 | -6.3% | $-2824.99 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11879 | 47.9 | 48.5 | $-6640.85 |
| ETH | 12902 | 47.9 | 47.4 | $-6328.15 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
