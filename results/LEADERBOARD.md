# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1936 windows, 43256 settled trades, 396 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 969 | 34.2 | 35.2 | $-736.98 | -7.6% | $263.02 | -1.8 | done | can't tell from luck |
| value_ev10 | 2236 | 38.6 | 39.0 | $-1073.64 | -4.8% | $-73.64 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 4206 | 50.4 | 49.7 | $-1233.88 | -2.9% | $-233.88 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3512 | 51.1 | 50.9 | $-1454.10 | -4.1% | $-454.10 | -2.5 | done | losing for real |
| value_ev5 | 3328 | 40.6 | 41.0 | $-1567.91 | -4.7% | $-567.91 | -2.3 | done | losing for real |
| momentum_60m_0.30pct | 3512 | 48.9 | 49.1 | $-1889.13 | -5.4% | $-889.13 | -3.2 | done | losing for real |
| trend_filter | 2498 | 48.4 | 50.2 | $-2214.35 | -8.9% | $-1214.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4206 | 49.6 | 50.3 | $-2280.48 | -5.4% | $-1280.48 | -3.6 | done | losing for real |
| coinflip | 6263 | 50.2 | 49.9 | $-2388.01 | -3.8% | $-1388.01 | -3.0 | done | losing for real |
| always_up | 6263 | 48.5 | 49.0 | $-3526.48 | -5.6% | $-2526.48 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6263 | 50.2 | 51.2 | $-3869.51 | -6.2% | $-2869.51 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12442 | 48.1 | 48.4 | $-6361.78 |
| ETH | 13504 | 48.0 | 47.4 | $-6288.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
