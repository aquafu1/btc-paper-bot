# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 8:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1682 windows, 39732 settled trades, 326 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 850 | 34.1 | 35.2 | $-694.92 | -8.2% | $305.08 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 3900 | 50.8 | 49.9 | $-992.01 | -2.5% | $7.99 | -1.6 | done | can't tell from luck |
| value_ev10 | 2006 | 38.4 | 39.1 | $-1117.63 | -5.6% | $-117.63 | -2.0 | done | losing for real |
| reversal_60m_0.30pct | 3252 | 51.2 | 50.9 | $-1388.97 | -4.3% | $-388.97 | -2.5 | done | losing for real |
| value_ev5 | 2992 | 40.3 | 41.0 | $-1622.76 | -5.4% | $-622.76 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3252 | 48.8 | 49.3 | $-1861.92 | -5.7% | $-861.92 | -3.3 | done | losing for real |
| trend_filter | 2318 | 48.3 | 50.3 | $-2151.37 | -9.3% | $-1151.37 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3900 | 49.2 | 50.2 | $-2404.01 | -6.2% | $-1404.01 | -3.9 | done | losing for real |
| coinflip | 5754 | 49.9 | 49.9 | $-2481.85 | -4.3% | $-1481.85 | -3.3 | done | losing for real |
| always_up | 5754 | 48.2 | 49.1 | $-3589.76 | -6.2% | $-2589.76 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5754 | 50.1 | 51.3 | $-3628.07 | -6.3% | $-2628.07 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10759 | 47.9 | 48.6 | $-6052.12 |
| ETH | 11663 | 47.8 | 47.6 | $-6296.91 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
