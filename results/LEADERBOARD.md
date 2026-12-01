# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 4:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1953 windows, 43500 settled trades, 376 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 982 | 34.5 | 35.3 | $-644.02 | -6.6% | $355.98 | -1.6 | done | can't tell from luck |
| value_ev10 | 2257 | 38.9 | 39.0 | $-932.91 | -4.1% | $67.09 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4227 | 50.4 | 49.7 | $-1245.28 | -2.9% | $-245.28 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3527 | 51.1 | 50.9 | $-1464.24 | -4.2% | $-464.24 | -2.5 | done | losing for real |
| value_ev5 | 3354 | 40.7 | 41.0 | $-1477.18 | -4.4% | $-477.18 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3527 | 48.9 | 49.1 | $-1875.13 | -5.3% | $-875.13 | -3.1 | done | losing for real |
| trend_filter | 2511 | 48.4 | 50.2 | $-2195.78 | -8.7% | $-1195.78 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4227 | 49.6 | 50.3 | $-2209.79 | -5.2% | $-1209.79 | -3.4 | done | losing for real |
| coinflip | 6296 | 50.2 | 49.9 | $-2394.33 | -3.8% | $-1394.33 | -3.0 | done | losing for real |
| always_up | 6296 | 48.6 | 49.0 | $-3455.59 | -5.5% | $-2455.59 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6296 | 50.2 | 51.2 | $-3796.66 | -6.0% | $-2796.66 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12560 | 48.1 | 48.4 | $-6172.92 |
| ETH | 13630 | 48.0 | 47.4 | $-5933.77 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
