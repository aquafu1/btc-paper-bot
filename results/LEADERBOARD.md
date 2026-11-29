# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 12:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1745 windows, 40458 settled trades, 329 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 884 | 33.7 | 35.2 | $-783.62 | -8.9% | $216.38 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 3946 | 50.7 | 49.9 | $-1103.59 | -2.8% | $-103.59 | -1.7 | done | can't tell from luck |
| value_ev10 | 2072 | 37.9 | 39.0 | $-1358.65 | -6.6% | $-358.65 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3272 | 51.1 | 50.9 | $-1424.56 | -4.4% | $-424.56 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3272 | 48.9 | 49.2 | $-1843.39 | -5.6% | $-843.39 | -3.2 | done | losing for real |
| value_ev5 | 3080 | 40.0 | 40.9 | $-1879.31 | -6.1% | $-879.31 | -2.9 | done | losing for real |
| trend_filter | 2346 | 48.3 | 50.3 | $-2168.09 | -9.2% | $-1168.09 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3946 | 49.3 | 50.2 | $-2342.55 | -5.9% | $-1342.55 | -3.8 | done | losing for real |
| coinflip | 5880 | 50.1 | 49.8 | $-2409.84 | -4.1% | $-1409.84 | -3.1 | done | losing for real |
| always_up | 5880 | 48.5 | 49.0 | $-3460.74 | -5.9% | $-2460.74 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5880 | 50.1 | 51.3 | $-3751.05 | -6.4% | $-2751.05 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11101 | 47.9 | 48.5 | $-6429.53 |
| ETH | 12047 | 47.8 | 47.5 | $-6511.63 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
