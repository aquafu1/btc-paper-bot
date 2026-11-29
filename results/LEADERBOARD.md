# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1776 windows, 40887 settled trades, 395 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 897 | 33.9 | 35.2 | $-736.42 | -8.2% | $263.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3984 | 50.6 | 49.8 | $-1080.29 | -2.7% | $-80.29 | -1.7 | done | can't tell from luck |
| value_ev10 | 2101 | 38.1 | 39.0 | $-1257.78 | -6.0% | $-257.78 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3304 | 51.2 | 50.9 | $-1376.05 | -4.2% | $-376.05 | -2.4 | done | losing for real |
| value_ev5 | 3123 | 40.2 | 40.9 | $-1746.91 | -5.6% | $-746.91 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3304 | 48.8 | 49.2 | $-1846.16 | -5.6% | $-846.16 | -3.2 | done | losing for real |
| trend_filter | 2364 | 48.3 | 50.3 | $-2197.73 | -9.3% | $-1197.73 | -4.6 | done | losing for real |
| coinflip | 5942 | 50.3 | 49.9 | $-2228.26 | -3.8% | $-1228.26 | -2.9 | done | losing for real |
| momentum_15m_0.10pct | 3984 | 49.4 | 50.3 | $-2326.03 | -5.8% | $-1326.03 | -3.7 | done | losing for real |
| always_up | 5942 | 48.4 | 49.0 | $-3565.99 | -6.0% | $-2565.99 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5942 | 50.1 | 51.3 | $-3796.23 | -6.4% | $-2796.23 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11298 | 47.9 | 48.5 | $-6297.31 |
| ETH | 12279 | 47.8 | 47.5 | $-6276.31 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
