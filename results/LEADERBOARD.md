# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 2:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1897 windows, 42623 settled trades, 391 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 938 | 33.6 | 35.2 | $-860.11 | -9.2% | $139.89 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4149 | 50.4 | 49.7 | $-1210.77 | -2.9% | $-210.77 | -1.9 | done | can't tell from luck |
| value_ev10 | 2190 | 38.2 | 39.0 | $-1291.63 | -5.9% | $-291.63 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3457 | 51.3 | 50.9 | $-1357.01 | -3.9% | $-357.01 | -2.4 | done | losing for real |
| value_ev5 | 3269 | 40.3 | 41.0 | $-1796.86 | -5.5% | $-796.86 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3457 | 48.7 | 49.1 | $-1931.38 | -5.6% | $-931.38 | -3.3 | done | losing for real |
| trend_filter | 2462 | 48.3 | 50.2 | $-2201.42 | -8.9% | $-1201.42 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4149 | 49.6 | 50.3 | $-2294.15 | -5.5% | $-1294.15 | -3.6 | done | losing for real |
| coinflip | 6184 | 50.2 | 49.9 | $-2343.23 | -3.8% | $-1343.23 | -3.0 | done | losing for real |
| always_up | 6184 | 48.4 | 49.0 | $-3689.05 | -6.0% | $-2689.05 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6184 | 50.2 | 51.2 | $-3804.00 | -6.2% | $-2804.00 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12134 | 48.0 | 48.5 | $-6717.80 |
| ETH | 13179 | 47.9 | 47.4 | $-6477.57 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
