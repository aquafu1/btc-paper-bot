# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 6:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1866 windows, 42168 settled trades, 406 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 924 | 33.8 | 35.2 | $-793.40 | -8.6% | $206.60 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4104 | 50.6 | 49.7 | $-1121.86 | -2.7% | $-121.86 | -1.7 | done | can't tell from luck |
| value_ev10 | 2169 | 38.3 | 39.0 | $-1244.63 | -5.7% | $-244.63 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3413 | 51.2 | 50.9 | $-1390.60 | -4.1% | $-390.60 | -2.4 | done | losing for real |
| value_ev5 | 3234 | 40.2 | 41.0 | $-1816.25 | -5.6% | $-816.25 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3413 | 48.8 | 49.1 | $-1861.06 | -5.5% | $-861.06 | -3.2 | done | losing for real |
| trend_filter | 2441 | 48.4 | 50.2 | $-2152.44 | -8.8% | $-1152.44 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4104 | 49.4 | 50.3 | $-2352.60 | -5.7% | $-1352.60 | -3.7 | done | losing for real |
| coinflip | 6122 | 50.1 | 49.9 | $-2462.37 | -4.0% | $-1462.37 | -3.2 | done | losing for real |
| always_up | 6122 | 48.4 | 49.0 | $-3599.20 | -5.9% | $-2599.20 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6122 | 50.2 | 51.2 | $-3755.84 | -6.1% | $-2755.84 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11914 | 47.9 | 48.5 | $-6679.07 |
| ETH | 12944 | 47.9 | 47.4 | $-6286.94 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
