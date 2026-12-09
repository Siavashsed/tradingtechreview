# Backlink content - Paper Trading Lies to You, So Test It Like a Skeptic
**URL:** https://siavashsed.github.io/tradingtechreview/paper-trading-before-real-capital/
**Generated:** 2026-12-09

---

## REDDIT
**Post to:** r/algotrading, r/Daytrading, r/alpaca
**Title:** My paper trading bot made 14% in five weeks and lost $212 live in three days. Anyone else get burned by paper fills?

Back in March 2022 my first mean-reversion bot ran on Alpaca's paper account and turned the default $100k into $114k in five weeks. I funded a live account with $5,000, felt pretty clever, and was down $212 within three days.

The problem was the universe. The bot traded thin small-caps, and paper fills are far too generous there. You get the price you saw, instantly, with no queue position, no slippage and no partial fills. Live, the spread and the lack of depth ate the whole edge.

What I do differently now:

1. Paper trade for at least 60 trading days, not two weeks.
2. Assume every fill is a little too generous and haircut it. I add a pessimistic slippage estimate, and for thin names I assume I only get filled when price trades through my limit.
3. Log the quote at signal time and compare it to the paper fill, so you can see how big the gap really is.
4. Filter out anything with low average volume before trusting any result.
5. Go live with a tiny size first and compare live fills to paper fills on the same signals.

Paper trading is still useful for testing your plumbing and logic. It just can't tell you what your execution will cost.

Curious what slippage assumptions others use for small-caps? Full breakdown here: https://siavashsed.github.io/tradingtechreview/paper-trading-before-real-capital/

---

## LINKEDIN
**Hook:** My trading bot made 14% on paper in five weeks, then lost money live in three days.

In March 2022 my first mean-reversion bot turned a default $100,000 paper balance into $114,000. I funded a live account with $5,000 and lost $212 in three days.

The bot traded thin small-caps. Paper accounts fill you at the price you see, instantly, with no queue, no slippage and no partial fills. In illiquid names, that generosity is the entire edge. Live, it vanished.

The lesson I took as an engineer: treat a simulator like any other test environment. It validates your logic and plumbing, but it does not validate your assumptions about the real world.

So now I paper trade for at least 60 trading days, haircut every fill, filter by liquidity, and go live at tiny size to compare real fills against simulated ones before scaling.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/paper-trading-before-real-capital/

#AlgorithmicTrading #QuantTrading #PaperTrading #TradingTechnology #RiskManagement

---

## QUORA
**Answer this question:** Is paper trading a reliable way to test a trading strategy before using real money?

Partly. Paper trading is reliable for testing whether your code works. It is much less reliable for telling you whether your strategy makes money.

I learned this the hard way. In March 2022 my first mean-reversion bot ran on Alpaca's paper account and turned a default $100,000 balance into $114,000 in five weeks. I funded a live account with $5,000 and lost $212 in three days. The bot traded thin small-caps, and the paper account filled me far more generously than a real market ever would.

Here is why paper results flatter you:

1. Fills are optimistic. You usually get the displayed price instantly, with no queue position and often no partial fills.
2. Slippage is minimal or absent. In liquid large-caps that matters little. In thin stocks it can be the whole edge.
3. Your own orders never move the market in a simulation.
4. There is no emotional pressure, so you will follow rules on paper that you might break with real money.

How to use paper trading properly:

- Run it for at least 60 trading days so you see different market conditions, not just one lucky stretch.
- Assume every fill is a little too good and subtract a conservative slippage and spread cost from your results.
- Record the quote at the moment of each signal and compare it with the simulated fill.
- Exclude low-volume instruments from your test universe.
- When you go live, start very small and compare live fills against paper fills on the same signals. The gap tells you how much of your paper edge was real.

If the strategy still looks profitable after those haircuts, you have much better evidence than a raw paper equity curve. I wrote up my full process, with the numbers, here as additional reading: https://siavashsed.github.io/tradingtechreview/paper-trading-before-real-capital/

Treat paper trading as a test of your infrastructure and a rough filter, never as proof of profit.
