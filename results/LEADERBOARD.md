# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 8:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1873 windows, 42271 settled trades, 409 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 928 | 33.7 | 35.2 | $-807.24 | -8.7% | $192.76 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4111 | 50.5 | 49.7 | $-1175.79 | -2.9% | $-175.79 | -1.8 | done | can't tell from luck |
| value_ev10 | 2175 | 38.2 | 39.0 | $-1278.48 | -5.9% | $-278.48 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3424 | 51.3 | 50.9 | $-1352.92 | -4.0% | $-352.92 | -2.4 | done | losing for real |
| value_ev5 | 3244 | 40.2 | 41.0 | $-1830.12 | -5.6% | $-830.12 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3424 | 48.7 | 49.1 | $-1910.11 | -5.6% | $-910.11 | -3.2 | done | losing for real |
| trend_filter | 2446 | 48.4 | 50.2 | $-2160.99 | -8.8% | $-1160.99 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4111 | 49.5 | 50.3 | $-2313.25 | -5.6% | $-1313.25 | -3.6 | done | losing for real |
| coinflip | 6136 | 50.1 | 49.9 | $-2452.33 | -4.0% | $-1452.33 | -3.1 | done | losing for real |
| always_up | 6136 | 48.5 | 49.0 | $-3561.83 | -5.8% | $-2561.83 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6136 | 50.2 | 51.2 | $-3739.33 | -6.1% | $-2739.33 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11964 | 48.0 | 48.5 | $-6672.30 |
| ETH | 12997 | 47.9 | 47.4 | $-6325.84 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
