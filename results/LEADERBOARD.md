# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 9:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1684 windows, 39764 settled trades, 334 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 853 | 34.0 | 35.2 | $-724.92 | -8.5% | $275.08 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3903 | 50.8 | 49.9 | $-1022.01 | -2.6% | $-22.01 | -1.6 | done | can't tell from luck |
| value_ev10 | 2009 | 38.3 | 39.0 | $-1147.63 | -5.7% | $-147.63 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3253 | 51.2 | 50.9 | $-1384.90 | -4.3% | $-384.90 | -2.5 | done | losing for real |
| value_ev5 | 2995 | 40.3 | 41.0 | $-1652.76 | -5.5% | $-652.76 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3253 | 48.8 | 49.3 | $-1871.92 | -5.8% | $-871.92 | -3.3 | done | losing for real |
| trend_filter | 2318 | 48.3 | 50.3 | $-2151.37 | -9.3% | $-1151.37 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3903 | 49.2 | 50.2 | $-2383.67 | -6.1% | $-1383.67 | -3.8 | done | losing for real |
| coinflip | 5759 | 50.0 | 49.9 | $-2453.36 | -4.3% | $-1453.36 | -3.2 | done | losing for real |
| always_up | 5759 | 48.3 | 49.1 | $-3575.34 | -6.2% | $-2575.34 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5759 | 50.1 | 51.3 | $-3599.58 | -6.3% | $-2599.58 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10778 | 47.9 | 48.5 | $-6087.83 |
| ETH | 11676 | 47.8 | 47.6 | $-6295.39 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
