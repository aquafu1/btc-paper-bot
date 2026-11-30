# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 1:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1893 windows, 42564 settled trades, 398 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 936 | 33.5 | 35.2 | $-866.52 | -9.3% | $133.48 | -2.2 | done | losing for real |
| reversal_15m_0.10pct | 4145 | 50.4 | 49.7 | $-1206.64 | -2.9% | $-206.64 | -1.9 | done | can't tell from luck |
| value_ev10 | 2188 | 38.2 | 39.0 | $-1298.05 | -5.9% | $-298.05 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3449 | 51.3 | 50.9 | $-1312.88 | -3.8% | $-312.88 | -2.3 | done | losing for real |
| value_ev5 | 3265 | 40.3 | 41.0 | $-1808.13 | -5.5% | $-808.13 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3449 | 48.7 | 49.1 | $-1972.49 | -5.7% | $-972.49 | -3.3 | done | losing for real |
| trend_filter | 2459 | 48.4 | 50.2 | $-2196.27 | -8.9% | $-1196.27 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4145 | 49.6 | 50.3 | $-2297.22 | -5.5% | $-1297.22 | -3.6 | done | losing for real |
| coinflip | 6176 | 50.2 | 49.9 | $-2367.40 | -3.8% | $-1367.40 | -3.0 | done | losing for real |
| always_up | 6176 | 48.4 | 49.0 | $-3644.92 | -5.9% | $-2644.92 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6176 | 50.2 | 51.2 | $-3748.86 | -6.1% | $-2748.86 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12107 | 48.0 | 48.5 | $-6704.35 |
| ETH | 13147 | 47.9 | 47.4 | $-6430.80 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
