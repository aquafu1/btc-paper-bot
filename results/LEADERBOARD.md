# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 7:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1918 windows, 42975 settled trades, 446 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 949 | 33.8 | 35.3 | $-826.08 | -8.7% | $173.92 | -2.1 | done | losing for real |
| value_ev10 | 2212 | 38.5 | 39.1 | $-1175.08 | -5.3% | $-175.08 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4183 | 50.4 | 49.7 | $-1245.79 | -3.0% | $-245.79 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3494 | 51.2 | 50.9 | $-1409.94 | -4.0% | $-409.94 | -2.4 | done | losing for real |
| value_ev5 | 3299 | 40.6 | 41.0 | $-1662.13 | -5.0% | $-662.13 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3494 | 48.8 | 49.1 | $-1890.77 | -5.4% | $-890.77 | -3.2 | done | losing for real |
| trend_filter | 2483 | 48.4 | 50.2 | $-2172.36 | -8.7% | $-1172.36 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4183 | 49.6 | 50.3 | $-2269.12 | -5.4% | $-1269.12 | -3.5 | done | losing for real |
| coinflip | 6226 | 50.3 | 49.9 | $-2337.36 | -3.8% | $-1337.36 | -3.0 | done | losing for real |
| always_up | 6226 | 48.5 | 49.0 | $-3600.65 | -5.8% | $-2600.65 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6226 | 50.2 | 51.2 | $-3759.70 | -6.0% | $-2759.70 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12299 | 48.1 | 48.5 | $-6479.45 |
| ETH | 13366 | 48.0 | 47.4 | $-6285.31 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
