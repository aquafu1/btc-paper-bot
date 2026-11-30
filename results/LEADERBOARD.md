# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 4:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1857 windows, 42048 settled trades, 357 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 922 | 33.7 | 35.1 | $-790.57 | -8.6% | $209.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4096 | 50.7 | 49.7 | $-1059.33 | -2.6% | $-59.33 | -1.6 | done | can't tell from luck |
| value_ev10 | 2161 | 38.2 | 39.0 | $-1266.62 | -5.9% | $-266.62 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3402 | 51.3 | 50.9 | $-1341.28 | -3.9% | $-341.28 | -2.3 | done | losing for real |
| value_ev5 | 3221 | 40.1 | 41.0 | $-1851.30 | -5.7% | $-851.30 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3402 | 48.7 | 49.1 | $-1905.26 | -5.6% | $-905.26 | -3.2 | done | losing for real |
| trend_filter | 2433 | 48.3 | 50.2 | $-2209.17 | -9.1% | $-1209.17 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4096 | 49.3 | 50.3 | $-2412.05 | -5.9% | $-1412.05 | -3.8 | done | losing for real |
| coinflip | 6105 | 50.1 | 49.9 | $-2483.83 | -4.1% | $-1483.83 | -3.2 | done | losing for real |
| always_up | 6105 | 48.4 | 49.0 | $-3595.35 | -5.9% | $-2595.35 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6105 | 50.1 | 51.2 | $-3861.53 | -6.3% | $-2861.53 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11853 | 47.9 | 48.5 | $-6763.43 |
| ETH | 12885 | 47.8 | 47.4 | $-6428.63 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
