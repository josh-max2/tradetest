# Weather Income dashboard

https://josh-max2.github.io/tradetest/

One page (`index.html`). It reads `data/income.json` and calculates everything in the browser: return on capital, swing, Sharpe, rolling figures,
95% ranges, expected return per 30 days, and two re-allocation plans (most revenue, best Sharpe).

`data/income.json` is written and pushed by `fablefun/kalshi_research/income_dash.py` (scheduled task KalshiIncomeDash, hourly) from each live
strategy's own settled fills. Nothing here trades.

The pages that were here before 2026-11-30 (calendar, live, monitor, outlook, experiment, rung v2, appendix) are kept in `old/` and are no longer linked;
their data files stopped updating when the bots moved to the server on 2026-11-15.
