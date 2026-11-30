# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 2:30 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1898 windows, 42639 settled trades, 393 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 938 | 33.6 | 35.2 | $-860.11 | -9.2% | $139.89 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4150 | 50.4 | 49.7 | $-1220.77 | -2.9% | $-220.77 | -1.9 | done | can't tell from luck |
| value_ev10 | 2191 | 38.2 | 39.0 | $-1277.96 | -5.8% | $-277.96 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3459 | 51.2 | 50.9 | $-1377.01 | -4.0% | $-377.01 | -2.4 | done | losing for real |
| value_ev5 | 3270 | 40.3 | 41.0 | $-1783.18 | -5.5% | $-783.18 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3459 | 48.8 | 49.1 | $-1903.46 | -5.5% | $-903.46 | -3.2 | done | losing for real |
| trend_filter | 2464 | 48.4 | 50.2 | $-2173.49 | -8.8% | $-1173.49 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4150 | 49.6 | 50.3 | $-2280.48 | -5.5% | $-1280.48 | -3.6 | done | losing for real |
| coinflip | 6186 | 50.2 | 49.9 | $-2338.98 | -3.8% | $-1338.98 | -3.0 | done | losing for real |
| always_up | 6186 | 48.4 | 49.0 | $-3709.05 | -6.0% | $-2709.05 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6186 | 50.2 | 51.2 | $-3776.08 | -6.1% | $-2776.08 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12140 | 48.0 | 48.5 | $-6680.80 |
| ETH | 13189 | 47.9 | 47.4 | $-6435.55 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
