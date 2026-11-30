# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 10:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1882 windows, 42419 settled trades, 402 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 933 | 33.7 | 35.2 | $-836.52 | -9.0% | $163.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4129 | 50.5 | 49.7 | $-1160.25 | -2.8% | $-160.25 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3437 | 51.4 | 50.9 | $-1285.33 | -3.7% | $-285.33 | -2.2 | done | losing for real |
| value_ev10 | 2181 | 38.2 | 39.0 | $-1296.15 | -5.9% | $-296.15 | -2.3 | done | losing for real |
| value_ev5 | 3255 | 40.3 | 41.0 | $-1795.73 | -5.5% | $-795.73 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3437 | 48.6 | 49.1 | $-1990.79 | -5.8% | $-990.79 | -3.4 | done | losing for real |
| trend_filter | 2453 | 48.3 | 50.2 | $-2201.19 | -9.0% | $-1201.19 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4129 | 49.5 | 50.3 | $-2349.74 | -5.7% | $-1349.74 | -3.7 | done | losing for real |
| coinflip | 6155 | 50.2 | 49.9 | $-2417.33 | -3.9% | $-1417.33 | -3.1 | done | losing for real |
| always_up | 6155 | 48.4 | 49.0 | $-3576.34 | -5.8% | $-2576.34 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6155 | 50.2 | 51.2 | $-3769.49 | -6.1% | $-2769.49 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12032 | 48.0 | 48.5 | $-6683.59 |
| ETH | 13077 | 47.9 | 47.4 | $-6411.04 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
