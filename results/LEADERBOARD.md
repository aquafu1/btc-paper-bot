# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 7:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1965 windows, 43656 settled trades, 350 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 988 | 34.6 | 35.3 | $-636.74 | -6.4% | $363.26 | -1.5 | done | can't tell from luck |
| value_ev10 | 2269 | 39.0 | 39.0 | $-902.28 | -4.0% | $97.72 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4240 | 50.5 | 49.7 | $-1182.09 | -2.8% | $-182.09 | -1.8 | done | can't tell from luck |
| value_ev5 | 3369 | 40.8 | 41.0 | $-1437.47 | -4.3% | $-437.47 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3533 | 51.1 | 50.9 | $-1452.33 | -4.1% | $-452.33 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3533 | 48.9 | 49.1 | $-1887.99 | -5.3% | $-887.99 | -3.2 | done | losing for real |
| trend_filter | 2518 | 48.5 | 50.2 | $-2178.84 | -8.7% | $-1178.84 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4240 | 49.5 | 50.2 | $-2278.84 | -5.4% | $-1278.84 | -3.5 | done | losing for real |
| coinflip | 6322 | 50.3 | 49.9 | $-2366.90 | -3.7% | $-1366.90 | -3.0 | done | losing for real |
| always_up | 6322 | 48.6 | 49.0 | $-3455.71 | -5.5% | $-2455.71 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6322 | 50.1 | 51.2 | $-3843.47 | -6.1% | $-2843.47 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12637 | 48.2 | 48.4 | $-6210.74 |
| ETH | 13709 | 48.1 | 47.4 | $-5827.67 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
