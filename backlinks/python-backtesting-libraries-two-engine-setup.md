# Backlink content - The Best Python Backtesting Library Is Two Libraries
**URL:** https://siavashsed.github.io/tradingtechreview/python-backtesting-libraries-two-engine-setup/
**Generated:** 2026-12-27

---

## REDDIT
**Post to:** r/algotrading, r/Python, r/algorithmictrading
**Title:** Are you checking your backtest fills before you trust the Sharpe ratio?

In March 2023, at 1:40 in the morning, I was staring at an ETH mean reversion test showing a 2.9 Sharpe. The catch: I'd filled every order at the close of the same bar that produced the signal. In live trading you only know that close once the bar is finished, so that fill is an assumption you may never get.

Since then I treat backtesting as two separate jobs. The first is screening lots of ideas quickly, where vectorbt works well. The second is trying to break the survivors in an event-driven engine like NautilusTrader, where order handling and execution get modeled in much more detail. If you're just starting out, backtesting.py is an easier first stop.

One cheap check before any of that: lag your entries and exits by one bar and rerun. If the edge mostly disappears, you've learned something important.

Curious how others handle this. Do you run two engines, or make one do both?

Disclosure: the link is my own write-up.

Full breakdown here: https://siavashsed.github.io/tradingtechreview/python-backtesting-libraries-two-engine-setup/

---

## LINKEDIN
**Hook:** My 2.9 Sharpe backtest had a problem: it traded at prices I couldn't count on getting.

It was an ETH mean reversion test in March 2023. Every order filled at the close of the same bar that produced the signal. The code ran fine, but the assumption underneath it was far too generous.

That changed how I think about backtesting tools. Screening ideas and validating them are different jobs, and they reward different designs.

For most traders who code, I suggest vectorbt to screen many ideas quickly, then NautilusTrader to stress the survivors with event-driven execution. If you're new, backtesting.py is an easier place to start.

Whichever you choose, find out exactly when your engine fills an order. That one detail can change how good a strategy looks.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/python-backtesting-libraries-two-engine-setup/

#AlgorithmicTrading #Python #Backtesting #QuantitativeFinance #TradingTechnology

---

## QUORA
**Answer this question:** What is the best Python library for backtesting trading strategies?

For most traders who can code, I don't think one library is the best answer. I'd use two, because backtesting involves two different jobs.

The first job is screening. You have many ideas and parameter combinations, and most of them won't work. vectorbt is well suited to this because it is vectorized: it runs large numbers of variations over price arrays very quickly.

The second job is validation. For the few strategies that survive, you want to know how they behave when orders arrive one event at a time. NautilusTrader is event-driven and models order types and execution in far more detail. It takes longer to learn, so I wouldn't use it to test every passing thought.

If you're new to all of this, start with backtesting.py. Its API is small, and you can get a readable strategy running quickly.

Whatever you pick, check your fill assumptions. In March 2023 I had an ETH mean reversion test showing a 2.9 Sharpe, and I had filled every order at the close of the same bar that produced the signal. That is a price you can't count on, since the signal doesn't exist until the bar has closed.

So ask three questions of any backtest. When is the signal known? When is the earliest the order could realistically fill? What do fees and slippage do to the result? A simple test is to delay every entry and exit by one bar and compare.

Also keep some data untouched until the end. A faster screener makes it easier to find parameters that only fit the past.

I've written up the two-engine setup in more detail, if you'd like further reading (my own article): https://siavashsed.github.io/tradingtechreview/python-backtesting-libraries-two-engine-setup/

— Alex Turner
