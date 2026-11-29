# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 7:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1775 windows, 40868 settled trades, 395 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 896 | 33.8 | 35.2 | $-758.45 | -8.5% | $241.55 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3982 | 50.6 | 49.8 | $-1129.36 | -2.8% | $-129.36 | -1.8 | done | can't tell from luck |
| value_ev10 | 2099 | 38.0 | 39.0 | $-1306.85 | -6.2% | $-306.85 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3302 | 51.1 | 50.9 | $-1425.12 | -4.3% | $-425.12 | -2.5 | done | losing for real |
| value_ev5 | 3121 | 40.1 | 40.9 | $-1795.98 | -5.8% | $-795.98 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3302 | 48.9 | 49.2 | $-1826.16 | -5.5% | $-826.16 | -3.2 | done | losing for real |
| trend_filter | 2364 | 48.3 | 50.3 | $-2197.73 | -9.3% | $-1197.73 | -4.6 | done | losing for real |
| coinflip | 5940 | 50.3 | 49.9 | $-2245.30 | -3.8% | $-1245.30 | -2.9 | done | losing for real |
| momentum_15m_0.10pct | 3982 | 49.4 | 50.2 | $-2306.03 | -5.8% | $-1306.03 | -3.7 | done | losing for real |
| always_up | 5940 | 48.4 | 49.0 | $-3545.99 | -6.0% | $-2545.99 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5940 | 50.1 | 51.3 | $-3845.31 | -6.5% | $-2845.31 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11289 | 47.9 | 48.5 | $-6429.54 |
| ETH | 12269 | 47.8 | 47.5 | $-6368.52 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
