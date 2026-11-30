# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 7:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1871 windows, 42244 settled trades, 405 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 927 | 33.8 | 35.2 | $-797.24 | -8.6% | $202.76 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4109 | 50.5 | 49.8 | $-1155.79 | -2.8% | $-155.79 | -1.8 | done | can't tell from luck |
| value_ev10 | 2174 | 38.2 | 39.0 | $-1268.48 | -5.8% | $-268.48 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3422 | 51.3 | 50.9 | $-1347.81 | -3.9% | $-347.81 | -2.3 | done | losing for real |
| value_ev5 | 3242 | 40.2 | 41.0 | $-1827.29 | -5.6% | $-827.29 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3422 | 48.7 | 49.1 | $-1907.89 | -5.6% | $-907.89 | -3.2 | done | losing for real |
| trend_filter | 2443 | 48.4 | 50.2 | $-2148.77 | -8.8% | $-1148.77 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4109 | 49.5 | 50.3 | $-2327.91 | -5.7% | $-1327.91 | -3.7 | done | losing for real |
| coinflip | 6132 | 50.2 | 49.9 | $-2427.22 | -4.0% | $-1427.22 | -3.1 | done | losing for real |
| always_up | 6132 | 48.5 | 49.0 | $-3521.83 | -5.7% | $-2521.83 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6132 | 50.2 | 51.2 | $-3717.11 | -6.1% | $-2717.11 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11950 | 48.0 | 48.5 | $-6578.97 |
| ETH | 12984 | 47.9 | 47.4 | $-6284.13 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
