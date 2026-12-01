# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 6:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1963 windows, 43629 settled trades, 364 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 987 | 34.7 | 35.3 | $-626.74 | -6.3% | $373.26 | -1.5 | done | can't tell from luck |
| value_ev10 | 2267 | 39.0 | 39.0 | $-901.05 | -4.0% | $98.95 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4238 | 50.5 | 49.7 | $-1180.86 | -2.8% | $-180.86 | -1.8 | done | can't tell from luck |
| value_ev5 | 3367 | 40.8 | 41.0 | $-1436.24 | -4.3% | $-436.24 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3532 | 51.1 | 50.9 | $-1460.43 | -4.1% | $-460.43 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3532 | 48.9 | 49.1 | $-1877.99 | -5.3% | $-877.99 | -3.1 | done | losing for real |
| trend_filter | 2517 | 48.4 | 50.2 | $-2190.21 | -8.7% | $-1190.21 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4238 | 49.5 | 50.2 | $-2280.21 | -5.4% | $-1280.21 | -3.5 | done | losing for real |
| coinflip | 6317 | 50.3 | 49.9 | $-2356.04 | -3.7% | $-1356.04 | -3.0 | done | losing for real |
| always_up | 6317 | 48.6 | 49.0 | $-3445.85 | -5.5% | $-2445.85 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6317 | 50.1 | 51.2 | $-3849.02 | -6.1% | $-2849.02 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12621 | 48.2 | 48.4 | $-6159.66 |
| ETH | 13698 | 48.1 | 47.4 | $-5860.75 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
