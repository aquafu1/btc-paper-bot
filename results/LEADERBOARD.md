# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 12:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1891 windows, 42532 settled trades, 398 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 935 | 33.6 | 35.2 | $-856.52 | -9.2% | $143.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4143 | 50.5 | 49.7 | $-1186.64 | -2.9% | $-186.64 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3445 | 51.4 | 50.9 | $-1272.88 | -3.7% | $-272.88 | -2.2 | done | losing for real |
| value_ev10 | 2186 | 38.2 | 39.0 | $-1302.68 | -6.0% | $-302.68 | -2.3 | done | losing for real |
| value_ev5 | 3262 | 40.3 | 41.0 | $-1822.26 | -5.6% | $-822.26 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3445 | 48.6 | 49.1 | $-2012.43 | -5.8% | $-1012.43 | -3.4 | done | losing for real |
| trend_filter | 2457 | 48.3 | 50.2 | $-2220.03 | -9.0% | $-1220.03 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4143 | 49.5 | 50.3 | $-2320.98 | -5.6% | $-1320.98 | -3.6 | done | losing for real |
| coinflip | 6172 | 50.2 | 49.9 | $-2382.71 | -3.9% | $-1382.71 | -3.0 | done | losing for real |
| always_up | 6172 | 48.4 | 49.0 | $-3604.92 | -5.8% | $-2604.92 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6172 | 50.2 | 51.2 | $-3752.62 | -6.1% | $-2752.62 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12093 | 48.0 | 48.5 | $-6718.49 |
| ETH | 13129 | 47.9 | 47.4 | $-6431.96 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
