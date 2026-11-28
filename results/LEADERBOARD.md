# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 9:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1685 windows, 39772 settled trades, 348 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 854 | 34.1 | 35.2 | $-695.22 | -8.1% | $304.78 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 3903 | 50.8 | 49.9 | $-1022.01 | -2.6% | $-22.01 | -1.6 | done | can't tell from luck |
| value_ev10 | 2010 | 38.4 | 39.0 | $-1117.93 | -5.6% | $-117.93 | -2.0 | done | losing for real |
| reversal_60m_0.30pct | 3254 | 51.2 | 50.9 | $-1394.90 | -4.3% | $-394.90 | -2.5 | done | losing for real |
| value_ev5 | 2996 | 40.3 | 41.0 | $-1623.06 | -5.4% | $-623.06 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3254 | 48.8 | 49.2 | $-1842.22 | -5.7% | $-842.22 | -3.2 | done | losing for real |
| trend_filter | 2318 | 48.3 | 50.3 | $-2151.37 | -9.3% | $-1151.37 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3903 | 49.2 | 50.2 | $-2383.67 | -6.1% | $-1383.67 | -3.8 | done | losing for real |
| coinflip | 5760 | 50.0 | 49.9 | $-2463.36 | -4.3% | $-1463.36 | -3.3 | done | losing for real |
| always_up | 5760 | 48.3 | 49.0 | $-3545.64 | -6.2% | $-2545.64 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5760 | 50.1 | 51.3 | $-3609.58 | -6.3% | $-2609.58 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10778 | 47.9 | 48.5 | $-6087.83 |
| ETH | 11684 | 47.8 | 47.6 | $-6176.89 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
