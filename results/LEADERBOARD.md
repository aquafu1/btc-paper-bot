# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 10:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1976 windows, 43830 settled trades, 386 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 995 | 34.7 | 35.3 | $-629.58 | -6.3% | $370.42 | -1.5 | done | can't tell from luck |
| value_ev10 | 2283 | 39.0 | 39.0 | $-890.06 | -3.9% | $109.94 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4259 | 50.5 | 49.7 | $-1185.80 | -2.8% | $-185.80 | -1.8 | done | can't tell from luck |
| value_ev5 | 3385 | 40.8 | 41.0 | $-1424.10 | -4.2% | $-424.10 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3546 | 51.1 | 50.9 | $-1485.96 | -4.2% | $-485.96 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3546 | 48.9 | 49.1 | $-1864.09 | -5.3% | $-864.09 | -3.1 | done | losing for real |
| trend_filter | 2528 | 48.5 | 50.2 | $-2175.61 | -8.6% | $-1175.61 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4259 | 49.5 | 50.2 | $-2290.80 | -5.4% | $-1290.80 | -3.5 | done | losing for real |
| coinflip | 6343 | 50.3 | 49.9 | $-2346.11 | -3.7% | $-1346.11 | -3.0 | done | losing for real |
| always_up | 6343 | 48.5 | 49.0 | $-3501.28 | -5.5% | $-2501.28 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6343 | 50.1 | 51.2 | $-3861.47 | -6.1% | $-2861.47 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12732 | 48.2 | 48.4 | $-6145.82 |
| ETH | 13788 | 48.0 | 47.4 | $-5924.80 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
