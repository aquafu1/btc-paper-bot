# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 5:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1911 windows, 42866 settled trades, 446 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 946 | 33.6 | 35.2 | $-868.40 | -9.2% | $131.60 | -2.2 | done | losing for real |
| reversal_15m_0.10pct | 4170 | 50.5 | 49.7 | $-1196.62 | -2.9% | $-196.62 | -1.8 | done | can't tell from luck |
| value_ev10 | 2208 | 38.4 | 39.1 | $-1226.91 | -5.6% | $-226.91 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3483 | 51.1 | 50.9 | $-1441.78 | -4.1% | $-441.78 | -2.5 | done | losing for real |
| value_ev5 | 3291 | 40.5 | 41.0 | $-1694.69 | -5.1% | $-694.69 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3483 | 48.9 | 49.1 | $-1836.43 | -5.3% | $-836.43 | -3.1 | done | losing for real |
| trend_filter | 2479 | 48.5 | 50.2 | $-2132.36 | -8.6% | $-1132.36 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4170 | 49.5 | 50.3 | $-2312.10 | -5.5% | $-1312.10 | -3.6 | done | losing for real |
| coinflip | 6212 | 50.2 | 49.9 | $-2354.50 | -3.8% | $-1354.50 | -3.0 | done | losing for real |
| always_up | 6212 | 48.4 | 49.0 | $-3627.84 | -5.8% | $-2627.84 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6212 | 50.2 | 51.2 | $-3752.08 | -6.0% | $-2752.08 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12249 | 48.1 | 48.5 | $-6495.74 |
| ETH | 13307 | 47.9 | 47.4 | $-6363.73 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
