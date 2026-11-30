# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 7:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1871 windows, 42253 settled trades, 396 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 928 | 33.7 | 35.2 | $-807.24 | -8.7% | $192.76 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4109 | 50.5 | 49.8 | $-1155.79 | -2.8% | $-155.79 | -1.8 | done | can't tell from luck |
| value_ev10 | 2175 | 38.2 | 39.0 | $-1278.48 | -5.9% | $-278.48 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3423 | 51.3 | 50.9 | $-1342.92 | -3.9% | $-342.92 | -2.3 | done | losing for real |
| value_ev5 | 3243 | 40.2 | 41.0 | $-1837.29 | -5.7% | $-837.29 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3423 | 48.7 | 49.1 | $-1917.89 | -5.6% | $-917.89 | -3.3 | done | losing for real |
| trend_filter | 2444 | 48.4 | 50.2 | $-2158.77 | -8.8% | $-1158.77 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4109 | 49.5 | 50.3 | $-2327.91 | -5.7% | $-1327.91 | -3.7 | done | losing for real |
| coinflip | 6133 | 50.2 | 49.9 | $-2422.33 | -3.9% | $-1422.33 | -3.1 | done | losing for real |
| always_up | 6133 | 48.5 | 49.0 | $-3531.83 | -5.8% | $-2531.83 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6133 | 50.2 | 51.2 | $-3727.11 | -6.1% | $-2727.11 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11959 | 48.0 | 48.5 | $-6639.18 |
| ETH | 12984 | 47.9 | 47.4 | $-6284.13 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
