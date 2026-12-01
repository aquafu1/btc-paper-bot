# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1985 windows, 43975 settled trades, 397 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 1004 | 34.4 | 35.3 | $-719.58 | -7.2% | $280.42 | -1.7 | done | can't tell from luck |
| value_ev10 | 2297 | 38.9 | 39.0 | $-969.00 | -4.2% | $31.00 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4273 | 50.5 | 49.7 | $-1199.29 | -2.8% | $-199.29 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3556 | 51.1 | 50.8 | $-1484.30 | -4.2% | $-484.30 | -2.5 | done | losing for real |
| value_ev5 | 3399 | 40.7 | 41.0 | $-1503.04 | -4.4% | $-503.04 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3556 | 48.9 | 49.1 | $-1879.13 | -5.3% | $-879.13 | -3.1 | done | losing for real |
| trend_filter | 2534 | 48.4 | 50.2 | $-2199.73 | -8.7% | $-1199.73 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4273 | 49.5 | 50.2 | $-2312.90 | -5.4% | $-1312.90 | -3.6 | done | losing for real |
| coinflip | 6361 | 50.2 | 49.9 | $-2432.63 | -3.8% | $-1432.63 | -3.1 | done | losing for real |
| always_up | 6361 | 48.5 | 49.0 | $-3550.10 | -5.6% | $-2550.10 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6361 | 50.1 | 51.2 | $-3882.37 | -6.1% | $-2882.37 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12801 | 48.1 | 48.4 | $-6325.85 |
| ETH | 13864 | 48.0 | 47.3 | $-6222.00 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
