# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 9:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1925 windows, 43093 settled trades, 449 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 958 | 33.9 | 35.3 | $-813.16 | -8.5% | $186.84 | -2.0 | done | losing for real |
| value_ev10 | 2222 | 38.5 | 39.1 | $-1172.17 | -5.3% | $-172.17 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4194 | 50.5 | 49.7 | $-1199.49 | -2.9% | $-199.49 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3500 | 51.2 | 50.9 | $-1425.21 | -4.1% | $-425.21 | -2.5 | done | losing for real |
| value_ev5 | 3312 | 40.5 | 41.0 | $-1667.59 | -5.0% | $-667.59 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3500 | 48.8 | 49.1 | $-1891.85 | -5.4% | $-891.85 | -3.2 | done | losing for real |
| trend_filter | 2490 | 48.4 | 50.2 | $-2185.81 | -8.8% | $-1185.81 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4194 | 49.5 | 50.3 | $-2315.64 | -5.5% | $-1315.64 | -3.6 | done | losing for real |
| coinflip | 6241 | 50.3 | 49.9 | $-2330.16 | -3.7% | $-1330.16 | -3.0 | done | losing for real |
| always_up | 6241 | 48.5 | 49.0 | $-3576.62 | -5.7% | $-2576.62 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6241 | 50.2 | 51.2 | $-3793.74 | -6.1% | $-2793.74 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12363 | 48.1 | 48.5 | $-6470.05 |
| ETH | 13420 | 48.0 | 47.4 | $-6317.15 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
