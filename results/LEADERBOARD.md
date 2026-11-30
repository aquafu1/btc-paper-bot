# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 10:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1880 windows, 42390 settled trades, 395 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 933 | 33.7 | 35.2 | $-836.52 | -9.0% | $163.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4126 | 50.5 | 49.7 | $-1169.82 | -2.8% | $-169.82 | -1.8 | done | can't tell from luck |
| value_ev10 | 2181 | 38.2 | 39.0 | $-1296.15 | -5.9% | $-296.15 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3433 | 51.3 | 50.9 | $-1321.44 | -3.8% | $-321.44 | -2.3 | done | losing for real |
| value_ev5 | 3254 | 40.3 | 41.0 | $-1807.83 | -5.6% | $-807.83 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3433 | 48.7 | 49.1 | $-1950.79 | -5.7% | $-950.79 | -3.3 | done | losing for real |
| trend_filter | 2451 | 48.4 | 50.2 | $-2181.19 | -8.9% | $-1181.19 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4126 | 49.5 | 50.3 | $-2338.51 | -5.7% | $-1338.51 | -3.7 | done | losing for real |
| coinflip | 6151 | 50.2 | 49.9 | $-2434.67 | -4.0% | $-1434.67 | -3.1 | done | losing for real |
| always_up | 6151 | 48.4 | 49.0 | $-3590.35 | -5.8% | $-2590.35 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6151 | 50.2 | 51.2 | $-3766.04 | -6.1% | $-2766.04 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12020 | 48.0 | 48.5 | $-6709.76 |
| ETH | 13060 | 47.9 | 47.4 | $-6399.31 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
