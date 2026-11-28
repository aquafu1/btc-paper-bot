# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 3:05 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1708 windows, 40055 settled trades, 317 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 865 | 33.9 | 35.2 | $-762.42 | -8.8% | $237.58 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3921 | 50.7 | 49.9 | $-1093.16 | -2.8% | $-93.16 | -1.7 | done | can't tell from luck |
| value_ev10 | 2032 | 38.2 | 39.0 | $-1227.86 | -6.0% | $-227.86 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3264 | 51.2 | 50.9 | $-1391.28 | -4.3% | $-391.28 | -2.5 | done | losing for real |
| value_ev5 | 3032 | 40.1 | 41.0 | $-1766.07 | -5.8% | $-766.07 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3264 | 48.8 | 49.2 | $-1852.24 | -5.7% | $-852.24 | -3.2 | done | losing for real |
| trend_filter | 2332 | 48.3 | 50.4 | $-2173.48 | -9.3% | $-1173.48 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3921 | 49.3 | 50.2 | $-2346.73 | -6.0% | $-1346.73 | -3.8 | done | losing for real |
| coinflip | 5808 | 50.0 | 49.9 | $-2452.32 | -4.2% | $-1452.32 | -3.2 | done | losing for real |
| always_up | 5808 | 48.3 | 49.0 | $-3561.88 | -6.1% | $-2561.88 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5808 | 50.2 | 51.3 | $-3584.96 | -6.2% | $-2584.96 | -4.8 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10914 | 47.9 | 48.5 | $-6273.36 |
| ETH | 11831 | 47.8 | 47.6 | $-6354.80 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
