# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 11:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1934 windows, 43224 settled trades, 412 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 965 | 34.0 | 35.2 | $-773.84 | -8.0% | $226.16 | -1.9 | done | can't tell from luck |
| value_ev10 | 2231 | 38.5 | 39.0 | $-1129.72 | -5.1% | $-129.72 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 4205 | 50.4 | 49.7 | $-1250.90 | -3.0% | $-250.90 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3512 | 51.1 | 50.9 | $-1454.10 | -4.1% | $-454.10 | -2.5 | done | losing for real |
| value_ev5 | 3323 | 40.6 | 41.0 | $-1624.00 | -4.9% | $-624.00 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3512 | 48.9 | 49.1 | $-1889.13 | -5.4% | $-889.13 | -3.2 | done | losing for real |
| trend_filter | 2497 | 48.4 | 50.2 | $-2204.35 | -8.8% | $-1204.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4205 | 49.6 | 50.3 | $-2270.48 | -5.4% | $-1270.48 | -3.5 | done | losing for real |
| coinflip | 6258 | 50.3 | 49.9 | $-2338.01 | -3.7% | $-1338.01 | -3.0 | done | losing for real |
| always_up | 6258 | 48.5 | 49.0 | $-3547.69 | -5.7% | $-2547.69 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6258 | 50.2 | 51.2 | $-3835.32 | -6.1% | $-2835.32 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12421 | 48.1 | 48.4 | $-6435.58 |
| ETH | 13493 | 48.0 | 47.4 | $-6297.75 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
