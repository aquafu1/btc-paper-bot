# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 10:00 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1976 windows, 43820 settled trades, 396 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 995 | 34.7 | 35.3 | $-629.58 | -6.3% | $370.42 | -1.5 | done | can't tell from luck |
| value_ev10 | 2282 | 39.0 | 39.0 | $-880.06 | -3.9% | $119.94 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4258 | 50.5 | 49.7 | $-1190.91 | -2.8% | $-190.91 | -1.8 | done | can't tell from luck |
| value_ev5 | 3384 | 40.8 | 41.0 | $-1414.10 | -4.2% | $-414.10 | -2.0 | done | losing for real |
| reversal_60m_0.30pct | 3545 | 51.1 | 50.9 | $-1475.96 | -4.2% | $-475.96 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3545 | 48.9 | 49.1 | $-1869.20 | -5.3% | $-869.20 | -3.1 | done | losing for real |
| trend_filter | 2527 | 48.4 | 50.2 | $-2180.72 | -8.6% | $-1180.72 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4258 | 49.5 | 50.2 | $-2280.80 | -5.4% | $-1280.80 | -3.5 | done | losing for real |
| coinflip | 6342 | 50.3 | 49.9 | $-2351.22 | -3.7% | $-1351.22 | -3.0 | done | losing for real |
| always_up | 6342 | 48.5 | 49.0 | $-3506.39 | -5.5% | $-2506.39 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6342 | 50.1 | 51.2 | $-3866.59 | -6.1% | $-2866.59 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12722 | 48.2 | 48.4 | $-6136.52 |
| ETH | 13788 | 48.0 | 47.4 | $-5924.80 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
