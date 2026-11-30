# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 5:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1861 windows, 42107 settled trades, 374 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 922 | 33.7 | 35.1 | $-790.57 | -8.6% | $209.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4101 | 50.6 | 49.8 | $-1109.33 | -2.7% | $-109.33 | -1.7 | done | can't tell from luck |
| value_ev10 | 2165 | 38.2 | 39.0 | $-1238.40 | -5.7% | $-238.40 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3408 | 51.2 | 50.9 | $-1378.16 | -4.0% | $-378.16 | -2.4 | done | losing for real |
| value_ev5 | 3227 | 40.2 | 41.0 | $-1801.64 | -5.6% | $-801.64 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3408 | 48.8 | 49.1 | $-1862.30 | -5.5% | $-862.30 | -3.2 | done | losing for real |
| trend_filter | 2439 | 48.4 | 50.2 | $-2166.21 | -8.9% | $-1166.21 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4101 | 49.4 | 50.3 | $-2356.37 | -5.7% | $-1356.37 | -3.7 | done | losing for real |
| coinflip | 6112 | 50.1 | 49.9 | $-2473.36 | -4.0% | $-1473.36 | -3.2 | done | losing for real |
| always_up | 6112 | 48.5 | 49.0 | $-3516.67 | -5.8% | $-2516.67 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6112 | 50.1 | 51.2 | $-3805.96 | -6.2% | $-2805.96 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11885 | 48.0 | 48.5 | $-6601.41 |
| ETH | 12912 | 47.9 | 47.4 | $-6313.32 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
