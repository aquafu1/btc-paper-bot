# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 4:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1714 windows, 40123 settled trades, 318 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 869 | 33.8 | 35.2 | $-757.32 | -8.7% | $242.68 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3927 | 50.8 | 49.9 | $-1066.94 | -2.7% | $-66.94 | -1.7 | done | can't tell from luck |
| value_ev10 | 2040 | 38.1 | 39.0 | $-1262.76 | -6.2% | $-262.76 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3264 | 51.2 | 50.9 | $-1391.28 | -4.3% | $-391.28 | -2.5 | done | losing for real |
| value_ev5 | 3041 | 40.1 | 40.9 | $-1798.44 | -5.9% | $-798.44 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3264 | 48.8 | 49.2 | $-1852.24 | -5.7% | $-852.24 | -3.2 | done | losing for real |
| trend_filter | 2334 | 48.2 | 50.3 | $-2193.48 | -9.4% | $-1193.48 | -4.7 | done | losing for real |
| momentum_15m_0.10pct | 3927 | 49.2 | 50.2 | $-2369.34 | -6.0% | $-1369.34 | -3.8 | done | losing for real |
| coinflip | 5819 | 50.1 | 49.9 | $-2392.66 | -4.1% | $-1392.66 | -3.1 | done | losing for real |
| always_up | 5819 | 48.3 | 49.0 | $-3589.34 | -6.2% | $-2589.34 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5819 | 50.2 | 51.3 | $-3629.59 | -6.2% | $-2629.59 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10946 | 47.9 | 48.5 | $-6359.66 |
| ETH | 11867 | 47.8 | 47.5 | $-6359.51 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
