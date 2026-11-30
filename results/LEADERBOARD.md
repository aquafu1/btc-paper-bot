# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 2:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1898 windows, 42646 settled trades, 386 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 938 | 33.6 | 35.2 | $-860.11 | -9.2% | $139.89 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4151 | 50.4 | 49.7 | $-1230.77 | -3.0% | $-230.77 | -1.9 | done | can't tell from luck |
| value_ev10 | 2191 | 38.2 | 39.0 | $-1277.96 | -5.8% | $-277.96 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3460 | 51.2 | 50.9 | $-1387.01 | -4.0% | $-387.01 | -2.4 | done | losing for real |
| value_ev5 | 3270 | 40.3 | 41.0 | $-1783.18 | -5.5% | $-783.18 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3460 | 48.8 | 49.1 | $-1895.99 | -5.5% | $-895.99 | -3.2 | done | losing for real |
| trend_filter | 2464 | 48.4 | 50.2 | $-2173.49 | -8.8% | $-1173.49 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4151 | 49.6 | 50.3 | $-2273.01 | -5.5% | $-1273.01 | -3.6 | done | losing for real |
| coinflip | 6187 | 50.3 | 49.9 | $-2331.52 | -3.8% | $-1331.52 | -3.0 | done | losing for real |
| always_up | 6187 | 48.4 | 49.0 | $-3719.05 | -6.0% | $-2719.05 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6187 | 50.2 | 51.2 | $-3786.08 | -6.1% | $-2786.08 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12147 | 48.0 | 48.5 | $-6698.41 |
| ETH | 13189 | 47.9 | 47.4 | $-6435.55 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
