# Backlink content - Your Backtest Lied to You, and the Fills Prove It
**URL:** https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap/
**Generated:** 2026-12-05

---

## REDDIT
**Post to:** r/algotrading, r/FuturesTrading, r/Daytrading
**Title:** Why did my 2.1 Sharpe backtest turn into $412 live against a projected $2,900?

In March 2023 I ran a mean-reversion bot on ES futures through NinjaTrader. The four-year backtest showed a Sharpe of 2.1. Over 31 live sessions it made $412 against a projected $2,900. I spent weeks assuming the code was broken. It wasn't. The backtest simply never had to trade against anyone.

Two things did most of the damage. First, fills. A backtest assumes your limit order at the touch gets filled. Live, the orders that fill tend to be the ones price is about to run through, and the clean reversals often never fill at all. Second, I tuned parameters on the same data I used to grade the strategy, so part of that 2.1 was just a measure of how well I had fit noise.

What helped: modeling queue position pessimistically, adding slippage to every market exit, and holding out a slice of data I didn't touch until one final test.

Curious how others handle this. Do you haircut backtest results by a fixed percentage, or try to model fills directly?

Full breakdown here: https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap/

---

## LINKEDIN
**Hook:** My backtest promised $2,900. Live trading paid $412. The code wasn't the problem.

In March 2023 I ran a mean-reversion bot on ES futures through NinjaTrader. The four-year backtest showed a Sharpe of 2.1. Over 31 live sessions, it made $412.

As a software engineer, my first instinct was to hunt for a bug. There wasn't one. The backtest just never had to earn its fills. It assumed every limit order at the touch got executed, when in a live book you wait in a queue and the orders that do fill skew toward trades that go against you.

The second problem was mine. I tuned the parameters on the same data I used to evaluate them, so the result measured how well I had fit history, not how well the strategy would hold up.

The fix was unglamorous: pessimistic fill modeling, slippage on every exit, and a holdout set I only touched once.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap/

#AlgorithmicTrading #Backtesting #QuantTrading #FuturesTrading #TradingTechnology

---

## QUORA
**Answer this question:** Why does my trading strategy perform so much worse live than in a backtest?

Short answer: the backtest never had to trade against anyone, and you probably graded it on the same data you used to build it.

I learned this the expensive way. In March 2023 I ran a mean-reversion bot on ES futures through NinjaTrader. The four-year backtest showed a Sharpe of 2.1. Over 31 live sessions it made $412 against a projected $2,900.

The usual culprits, in rough order of how much they hurt me:

1. Fill assumptions. Most backtesters assume that if price touches your limit, you got filled. In a live book you sit in a queue. The fills you actually get skew toward trades where price keeps moving through your level, which are the losers, while the clean reversals often leave you unfilled.

2. Slippage and costs. Market exits, commissions and exchange fees look small per trade, but a mean-reversion edge is thin enough that they can eat most of it.

3. Overfitting. If you tuned parameters on the full four years and then reported performance on those same four years, the number measures how well you fit history, not how well you predict the future.

4. Regime drift. A strategy tuned to one volatility environment can quietly stop working in another.

What I would do now: hold out data you never touch until a single final test, model queue position pessimistically, add a slippage haircut to every exit, and run tiny size live for a month before trusting any number. Expect live results to land below the backtest, and treat a small gap as a good sign rather than a bad one.

If you want the longer version of my own case, including the fill analysis, I wrote it up here: https://siavashsed.github.io/tradingtechreview/backtest-vs-live-trading-gap/
