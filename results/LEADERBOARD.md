# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 8:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1875 windows, 42303 settled trades, 410 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 928 | 33.7 | 35.2 | $-807.24 | -8.7% | $192.76 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4115 | 50.5 | 49.7 | $-1168.43 | -2.8% | $-168.43 | -1.8 | done | can't tell from luck |
| value_ev10 | 2175 | 38.2 | 39.0 | $-1278.48 | -5.9% | $-278.48 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3428 | 51.3 | 50.9 | $-1345.55 | -3.9% | $-345.55 | -2.3 | done | losing for real |
| value_ev5 | 3246 | 40.3 | 41.0 | $-1810.54 | -5.6% | $-810.54 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3428 | 48.7 | 49.1 | $-1920.31 | -5.6% | $-920.31 | -3.3 | done | losing for real |
| trend_filter | 2448 | 48.4 | 50.2 | $-2151.19 | -8.8% | $-1151.19 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4115 | 49.5 | 50.3 | $-2323.45 | -5.6% | $-1323.45 | -3.7 | done | losing for real |
| coinflip | 6140 | 50.1 | 49.9 | $-2469.21 | -4.0% | $-1469.21 | -3.2 | done | losing for real |
| always_up | 6140 | 48.5 | 49.0 | $-3554.46 | -5.8% | $-2554.46 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6140 | 50.2 | 51.2 | $-3702.16 | -6.0% | $-2702.16 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11979 | 48.0 | 48.5 | $-6648.83 |
| ETH | 13014 | 47.9 | 47.4 | $-6297.96 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
