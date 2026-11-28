# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 5:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1716 windows, 40142 settled trades, 335 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 871 | 33.9 | 35.1 | $-735.97 | -8.4% | $264.03 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3928 | 50.8 | 49.9 | $-1035.59 | -2.6% | $-35.59 | -1.6 | done | can't tell from luck |
| value_ev10 | 2043 | 38.1 | 39.0 | $-1251.41 | -6.1% | $-251.41 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3264 | 51.2 | 50.9 | $-1391.28 | -4.3% | $-391.28 | -2.5 | done | losing for real |
| value_ev5 | 3044 | 40.1 | 40.9 | $-1787.09 | -5.9% | $-787.09 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3264 | 48.8 | 49.2 | $-1852.24 | -5.7% | $-852.24 | -3.2 | done | losing for real |
| trend_filter | 2334 | 48.2 | 50.3 | $-2193.48 | -9.4% | $-1193.48 | -4.7 | done | losing for real |
| momentum_15m_0.10pct | 3928 | 49.2 | 50.2 | $-2379.34 | -6.1% | $-1379.34 | -3.8 | done | losing for real |
| coinflip | 5822 | 50.1 | 49.8 | $-2381.31 | -4.1% | $-1381.31 | -3.1 | done | losing for real |
| always_up | 5822 | 48.3 | 49.0 | $-3587.77 | -6.2% | $-2587.77 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5822 | 50.2 | 51.3 | $-3628.02 | -6.2% | $-2628.02 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10957 | 47.9 | 48.5 | $-6406.52 |
| ETH | 11875 | 47.8 | 47.5 | $-6232.76 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
