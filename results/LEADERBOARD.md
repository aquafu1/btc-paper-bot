# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 4:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1857 windows, 42040 settled trades, 365 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 922 | 33.7 | 35.1 | $-790.57 | -8.6% | $209.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4095 | 50.6 | 49.7 | $-1074.81 | -2.6% | $-74.81 | -1.7 | done | can't tell from luck |
| value_ev10 | 2161 | 38.2 | 39.0 | $-1266.62 | -5.9% | $-266.62 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3401 | 51.2 | 50.9 | $-1356.77 | -4.0% | $-356.77 | -2.4 | done | losing for real |
| value_ev5 | 3221 | 40.1 | 41.0 | $-1851.30 | -5.7% | $-851.30 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3401 | 48.8 | 49.1 | $-1895.26 | -5.6% | $-895.26 | -3.2 | done | losing for real |
| trend_filter | 2432 | 48.3 | 50.2 | $-2199.17 | -9.0% | $-1199.17 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4095 | 49.4 | 50.3 | $-2402.05 | -5.9% | $-1402.05 | -3.8 | done | losing for real |
| coinflip | 6104 | 50.1 | 49.9 | $-2473.83 | -4.1% | $-1473.83 | -3.2 | done | losing for real |
| always_up | 6104 | 48.4 | 49.0 | $-3610.84 | -5.9% | $-2610.84 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6104 | 50.1 | 51.2 | $-3851.53 | -6.3% | $-2851.53 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11853 | 47.9 | 48.5 | $-6763.43 |
| ETH | 12877 | 47.8 | 47.4 | $-6425.08 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
