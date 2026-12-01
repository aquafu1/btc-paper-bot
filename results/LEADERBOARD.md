# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 9:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1925 windows, 43082 settled trades, 460 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 957 | 34.0 | 35.3 | $-803.16 | -8.4% | $196.84 | -2.0 | done | can't tell from luck |
| value_ev10 | 2221 | 38.5 | 39.1 | $-1162.17 | -5.2% | $-162.17 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4193 | 50.4 | 49.7 | $-1204.17 | -2.9% | $-204.17 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3499 | 51.2 | 50.9 | $-1415.21 | -4.0% | $-415.21 | -2.4 | done | losing for real |
| value_ev5 | 3311 | 40.6 | 41.0 | $-1657.59 | -5.0% | $-657.59 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3499 | 48.8 | 49.1 | $-1896.53 | -5.4% | $-896.53 | -3.2 | done | losing for real |
| trend_filter | 2489 | 48.4 | 50.2 | $-2190.49 | -8.8% | $-1190.49 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4193 | 49.6 | 50.3 | $-2305.64 | -5.5% | $-1305.64 | -3.6 | done | losing for real |
| coinflip | 6240 | 50.3 | 49.9 | $-2334.84 | -3.7% | $-1334.84 | -3.0 | done | losing for real |
| always_up | 6240 | 48.5 | 49.0 | $-3581.30 | -5.7% | $-2581.30 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6240 | 50.2 | 51.2 | $-3798.42 | -6.1% | $-2798.42 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12352 | 48.1 | 48.5 | $-6448.13 |
| ETH | 13420 | 48.0 | 47.4 | $-6317.15 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
