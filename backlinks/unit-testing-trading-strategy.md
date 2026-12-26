# Backlink content - Your Backtest Can't Catch the Bug That Empties Your Account
**URL:** https://siavashsed.github.io/tradingtechreview/unit-testing-trading-strategy/
**Generated:** 2026-12-26

---

## REDDIT
**Post to:** r/algotrading, r/algorithmictrading, r/Python
**Title:** Do you unit test your strategy logic, or trust the backtest to catch bugs?

A backtest tells you how your code behaved on historical data. It doesn't tell you the code does what you meant.

I learned that one morning in March 2024, when my Alpaca paper account bought 4,180 shares of a stock I'd meant to buy about 41 of. Paper money, thankfully.

Now I test each decision separately, with a known input and an exact expected output, before any broker sees an order:

- Sizing: given this equity, price and stop, is the share count exactly what I calculated by hand?
- Bad inputs: what happens with a zero stop distance, a missing price or negative equity?
- Lookahead: does the signal for a given day stay identical if I delete every later row?
- Limits: can any path produce an order above my maximum position value?

The lookahead one is cheap to write and easy to overlook. A signal that peeks at tomorrow's close can make a backtest look great.

What checks do you run before letting a strategy place orders?

I wrote this up in more detail. Full breakdown here: https://siavashsed.github.io/tradingtechreview/unit-testing-trading-strategy/

---

## LINKEDIN
**Hook:** I meant to buy about 41 shares. My code bought 4,180.

It happened in March 2024, in an Alpaca paper account, so no real money was lost. The lesson stuck anyway.

A backtest measures how a strategy performed on past data. It can easily hide bad position sizing, or a signal that quietly reads tomorrow's close. In the second case, the bug can even make your results look better.

Unit testing asks a narrower question: given this exact input, does the code produce this exact output? Work out the share count by hand, then make the code match it. Remove future data and confirm that past signals don't change. Feed it a zero stop distance and check that it refuses to trade.

Test the decisions before a broker ever sees an order.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/unit-testing-trading-strategy/

#AlgorithmicTrading #UnitTesting #Python #Backtesting #RiskManagement

---

## QUORA
**Answer this question:** How do I test a trading algorithm for bugs before running it with real money?

Don't rely on the backtest alone. A backtest shows how your code performed on historical data, but it doesn't prove the code does what you intended. I test in layers.

First, unit test every decision. Give each function a known input and check the exact output. For position sizing, suppose you risk $100 on a trade with a $50 entry and a $48 stop. The risk per share is $2, so the function should return exactly 50 shares. Then try the awkward cases: a stop equal to the entry, a missing price, zero equity, or a result with a fraction of a share. Decide what should happen in each one and write it down as a test.

Second, test for lookahead bias. Calculate the signal for a date using the full dataset, then calculate it again with all later rows removed. The two answers should match. If they don't, your strategy is using information it couldn't have had at the time.

Third, add hard limits just before the order is sent, such as maximum shares, maximum position value and protection against duplicate orders. Test that these limits actually block bad orders.

Fourth, paper trade. This exercises data feeds, timing and broker responses that unit tests don't cover. In March 2024, my Alpaca paper account bought 4,180 shares when I had meant to buy about 41. I was very glad it wasn't a live account.

I've written more about this approach here: https://siavashsed.github.io/tradingtechreview/unit-testing-trading-strategy/

Finally, when you do go live, start small and compare every order with what you expected. Passing tests reduces the risk of bugs, but it doesn't make a strategy profitable or completely safe.

Alex Turner
