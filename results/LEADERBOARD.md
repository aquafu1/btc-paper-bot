# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1808 windows, 41339 settled trades, 411 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 910 | 33.5 | 35.2 | $-841.57 | -9.2% | $158.43 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4028 | 50.6 | 49.8 | $-1120.43 | -2.8% | $-120.43 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3339 | 51.3 | 50.9 | $-1330.61 | -4.0% | $-330.61 | -2.3 | done | losing for real |
| value_ev10 | 2125 | 37.8 | 39.0 | $-1409.20 | -6.6% | $-409.20 | -2.5 | done | losing for real |
| value_ev5 | 3162 | 39.9 | 40.9 | $-1958.12 | -6.2% | $-958.12 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3339 | 48.7 | 49.2 | $-1962.10 | -5.9% | $-962.10 | -3.4 | done | losing for real |
| trend_filter | 2390 | 48.3 | 50.3 | $-2236.19 | -9.4% | $-1236.19 | -4.7 | done | losing for real |
| coinflip | 6006 | 50.2 | 49.8 | $-2328.69 | -3.9% | $-1328.69 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4028 | 49.4 | 50.2 | $-2364.48 | -5.9% | $-1364.48 | -3.8 | done | losing for real |
| always_up | 6006 | 48.3 | 49.0 | $-3691.19 | -6.1% | $-2691.19 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6006 | 50.1 | 51.2 | $-3811.42 | -6.3% | $-2811.42 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11527 | 47.8 | 48.4 | $-6817.32 |
| ETH | 12502 | 47.8 | 47.4 | $-6652.45 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
