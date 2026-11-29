# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:05 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1808 windows, 41357 settled trades, 393 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 910 | 33.5 | 35.2 | $-841.57 | -9.2% | $158.43 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4030 | 50.6 | 49.8 | $-1101.00 | -2.7% | $-101.00 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3341 | 51.3 | 50.9 | $-1311.17 | -3.9% | $-311.17 | -2.3 | done | losing for real |
| value_ev10 | 2126 | 37.9 | 39.0 | $-1398.90 | -6.6% | $-398.90 | -2.5 | done | losing for real |
| value_ev5 | 3163 | 39.9 | 40.9 | $-1947.82 | -6.2% | $-947.82 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3341 | 48.7 | 49.2 | $-1982.10 | -5.9% | $-982.10 | -3.4 | done | losing for real |
| trend_filter | 2392 | 48.2 | 50.3 | $-2256.19 | -9.4% | $-1256.19 | -4.7 | done | losing for real |
| coinflip | 6008 | 50.2 | 49.8 | $-2348.69 | -3.9% | $-1348.69 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4030 | 49.4 | 50.2 | $-2384.48 | -5.9% | $-1384.48 | -3.8 | done | losing for real |
| always_up | 6008 | 48.3 | 49.0 | $-3671.76 | -6.1% | $-2671.76 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6008 | 50.1 | 51.2 | $-3831.42 | -6.4% | $-2831.42 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11535 | 47.8 | 48.4 | $-6839.94 |
| ETH | 12512 | 47.8 | 47.4 | $-6650.93 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
