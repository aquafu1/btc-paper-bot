# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 12:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1698 windows, 39938 settled trades, 350 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 860 | 34.0 | 35.2 | $-734.51 | -8.5% | $265.49 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3915 | 50.7 | 49.9 | $-1079.84 | -2.8% | $-79.84 | -1.7 | done | can't tell from luck |
| value_ev10 | 2023 | 38.3 | 39.0 | $-1180.26 | -5.8% | $-180.26 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3261 | 51.1 | 50.9 | $-1395.83 | -4.3% | $-395.83 | -2.5 | done | losing for real |
| value_ev5 | 3016 | 40.2 | 41.0 | $-1689.07 | -5.6% | $-689.07 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3261 | 48.9 | 49.3 | $-1844.33 | -5.7% | $-844.33 | -3.2 | done | losing for real |
| trend_filter | 2329 | 48.3 | 50.4 | $-2161.25 | -9.3% | $-1161.25 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3915 | 49.3 | 50.2 | $-2340.42 | -6.0% | $-1340.42 | -3.8 | done | losing for real |
| coinflip | 5786 | 50.0 | 49.9 | $-2448.54 | -4.2% | $-1448.54 | -3.2 | done | losing for real |
| momentum_5m_0.00pct | 5786 | 50.2 | 51.3 | $-3545.61 | -6.1% | $-2545.61 | -4.8 | done | losing for real |
| always_up | 5786 | 48.3 | 49.0 | $-3589.35 | -6.2% | $-2589.35 | -4.7 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10859 | 47.9 | 48.5 | $-6196.18 |
| ETH | 11769 | 47.9 | 47.6 | $-6228.60 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
