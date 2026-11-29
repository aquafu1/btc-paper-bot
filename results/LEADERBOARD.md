# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 10:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1784 windows, 41009 settled trades, 377 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 899 | 33.8 | 35.2 | $-756.42 | -8.4% | $243.58 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3996 | 50.7 | 49.8 | $-1063.66 | -2.7% | $-63.66 | -1.7 | done | can't tell from luck |
| value_ev10 | 2108 | 38.0 | 39.0 | $-1306.16 | -6.2% | $-306.16 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3316 | 51.2 | 50.9 | $-1371.42 | -4.1% | $-371.42 | -2.4 | done | losing for real |
| value_ev5 | 3134 | 40.0 | 40.9 | $-1835.30 | -5.9% | $-835.30 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3316 | 48.8 | 49.2 | $-1868.22 | -5.6% | $-868.22 | -3.2 | done | losing for real |
| trend_filter | 2370 | 48.2 | 50.3 | $-2221.18 | -9.4% | $-1221.18 | -4.7 | done | losing for real |
| coinflip | 5958 | 50.2 | 49.9 | $-2282.55 | -3.8% | $-1282.55 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3996 | 49.3 | 50.3 | $-2360.46 | -5.9% | $-1360.46 | -3.8 | done | losing for real |
| always_up | 5958 | 48.4 | 49.0 | $-3569.76 | -6.0% | $-2569.76 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5958 | 50.1 | 51.3 | $-3816.69 | -6.4% | $-2816.69 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11364 | 47.9 | 48.5 | $-6428.41 |
| ETH | 12335 | 47.8 | 47.5 | $-6439.18 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
