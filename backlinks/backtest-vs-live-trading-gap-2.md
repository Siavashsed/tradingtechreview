# Backlink content - Your Backtest Filled Orders the Market Never Would Have
**URL:** https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap-2/
**Generated:** 2027-01-01

---

## REDDIT
**Post to:** r/algotrading, r/Daytrading, r/quant
**Title:** How pessimistic do you make your limit order fill assumptions in backtests?

Something that took me too long to appreciate: a price appearing on your chart doesn't mean you would have been filled there.

In March 2023 I put a small-cap mean reversion bot live after it showed a 2.1 Sharpe in Backtrader. By 10:15 on day one I had a limit order sitting unfilled at $14.32, and my assumptions about how it should have gone no longer looked safe.

A bar that touches your limit tells you nothing about your place in the queue or how much size traded there. With mean reversion this can bite hard, because the orders that fill easily are often the ones where price keeps moving against you.

What I'd check now: require price to trade through the limit, cap your size against bar volume, model spread and slippage by symbol, and count how many parameter combinations you tried before picking the winner.

Curious what others do. Do you use trade-through rules, tick data, or just paper trade until the fill rates make sense?

Full breakdown here: https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap-2/

---

## LINKEDIN
**Hook:** Your backtest may be filling orders the market never would have.

I learned this in March 2023. A small-cap mean reversion bot showed a 2.1 Sharpe in Backtrader. By 10:15 on its first live day, a limit order was sitting unfilled at $14.32.

A backtest is a simulation, and its assumptions about price, timing and data are often generous. A touched price gets treated as a fill. Liquidity gets taken for granted.

Then there is the harder problem: we tune strategies until they like the past. Every extra parameter tweak is another chance to fit noise.

Before trusting a result, make the simulation less friendly. Require trade-through on limits, add realistic costs, and hold back data you never touch during tuning.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap-2/

#AlgorithmicTrading #Backtesting #QuantitativeFinance #TradingTechnology #RiskManagement

---

## QUORA
**Answer this question:** Why does my trading strategy perform well in backtesting but poorly in live trading?

Usually for two reasons: the simulation was kinder than the market, and the strategy was shaped to fit the history you tested it on.

Start with fills. Many backtests assume that if price touched your limit, you got filled. In reality there may have been other orders ahead of you, or very little size traded at that level. I ran into this in March 2023 with a small-cap mean reversion bot that had shown a 2.1 Sharpe in Backtrader. By 10:15 on day one, I had a limit order sitting unfilled at $14.32.

Next, look at costs and timing. Check whether your test includes the spread, slippage, commissions and borrow fees for shorts. Make sure a signal calculated on a bar's close isn't executed at that same close unless you could really have done it.

Then check the data. If your symbol list only contains companies that still trade today, you have survivorship bias. Adjusted prices and later data revisions can also show you something you couldn't have known at the time.

Finally, there's overfitting. If you tried dozens of lookbacks, thresholds and filters and kept the best one, part of that performance is probably luck.

To narrow the gap:

1. Require price to trade through your limit before counting a fill.
2. Limit order size to a small share of actual volume.
3. Keep an out-of-sample period that you don't use for tuning.
4. Paper trade, then trade very small, and compare every live order with what the backtest expected.

That last comparison tells you where the difference comes from. I go into more detail here if useful: https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap-2/

– Alex Turner
