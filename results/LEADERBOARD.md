# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 4:20 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1713 windows, 40113 settled trades, 307 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 869 | 33.8 | 35.2 | $-757.32 | -8.7% | $242.68 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3926 | 50.8 | 49.9 | $-1056.94 | -2.7% | $-56.94 | -1.7 | done | can't tell from luck |
| value_ev10 | 2040 | 38.1 | 39.0 | $-1262.76 | -6.2% | $-262.76 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3264 | 51.2 | 50.9 | $-1391.28 | -4.3% | $-391.28 | -2.5 | done | losing for real |
| value_ev5 | 3040 | 40.1 | 40.9 | $-1800.97 | -5.9% | $-800.97 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3264 | 48.8 | 49.2 | $-1852.24 | -5.7% | $-852.24 | -3.2 | done | losing for real |
| trend_filter | 2333 | 48.3 | 50.3 | $-2183.48 | -9.4% | $-1183.48 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3926 | 49.2 | 50.2 | $-2371.87 | -6.0% | $-1371.87 | -3.8 | done | losing for real |
| coinflip | 5817 | 50.1 | 49.9 | $-2385.19 | -4.1% | $-1385.19 | -3.1 | done | losing for real |
| always_up | 5817 | 48.3 | 49.0 | $-3601.00 | -6.2% | $-2601.00 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5817 | 50.2 | 51.3 | $-3622.12 | -6.2% | $-2622.12 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10940 | 47.9 | 48.5 | $-6362.28 |
| ETH | 11863 | 47.8 | 47.5 | $-6338.65 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
