# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 4:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1954 windows, 43515 settled trades, 369 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 983 | 34.6 | 35.3 | $-633.31 | -6.4% | $366.69 | -1.5 | done | can't tell from luck |
| value_ev10 | 2259 | 38.9 | 39.0 | $-911.03 | -4.0% | $88.97 | -1.6 | done | can't tell from luck |
| reversal_15m_0.10pct | 4229 | 50.4 | 49.7 | $-1223.40 | -2.9% | $-223.40 | -1.9 | done | can't tell from luck |
| value_ev5 | 3356 | 40.7 | 41.0 | $-1455.31 | -4.3% | $-455.31 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3527 | 51.1 | 50.9 | $-1464.24 | -4.2% | $-464.24 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3527 | 48.9 | 49.1 | $-1875.13 | -5.3% | $-875.13 | -3.1 | done | losing for real |
| trend_filter | 2511 | 48.4 | 50.2 | $-2195.78 | -8.7% | $-1195.78 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4229 | 49.6 | 50.3 | $-2229.79 | -5.3% | $-1229.79 | -3.5 | done | losing for real |
| coinflip | 6298 | 50.2 | 49.9 | $-2393.17 | -3.8% | $-1393.17 | -3.0 | done | losing for real |
| always_up | 6298 | 48.6 | 49.0 | $-3433.72 | -5.5% | $-2433.72 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6298 | 50.2 | 51.2 | $-3816.66 | -6.1% | $-2816.66 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12568 | 48.2 | 48.4 | $-6149.36 |
| ETH | 13637 | 48.0 | 47.4 | $-5897.95 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
