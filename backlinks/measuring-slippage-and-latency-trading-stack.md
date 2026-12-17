# Backlink content - Your Backtest Ignores Slippage, and It's Costing You Real Money
**URL:** https://siavashsed.github.io/tradingtechreview/measuring-slippage-and-latency-trading-stack/
**Generated:** 2026-12-17

---

## REDDIT
**Post to:** r/algotrading, r/FuturesTrading, r/quant
**Title:** Live results drifting from your backtest? How are you measuring slippage and latency?

Something that took me far too long to figure out: when live results drift away from a backtest, most people blame the strategy. Often the strategy is fine and the fill model is wrong.

In March 2024 I ran a mean-reversion strategy on micro E-mini futures through Interactive Brokers, from a home server in Denver. The backtest looked clean. Live results didn't match, and for weeks I couldn't say why, because I wasn't recording the two things that matter: the price I decided to trade at versus the price I actually got, and the time between them.

Slippage is that price gap. Latency is the time the gap had to grow. Once I logged a decision timestamp and price next to every order submission, fill timestamp and fill price, the drift stopped being a mystery and became a number I could feed back into the backtest.

Curious how others handle this. Do you log decision-time price separately from order submission, or just compare fills to the backtest after the fact? And what slippage assumption do you use for thin overnight hours?

Full breakdown here: https://siavashsed.github.io/tradingtechreview/measuring-slippage-and-latency-trading-stack/

---

## LINKEDIN
**Hook:** Your backtest isn't wrong. It's just never been compared to what your broker actually filled.

Slippage is the gap between the price you decided to trade at and the price you actually got. Latency is the time that gap had to grow. Almost nobody measures either one.

That's why live results drift away from the backtest and nobody can explain it. In March 2024 I hit exactly this running a mean-reversion strategy on micro E-mini futures through Interactive Brokers from a home server in Denver.

As an engineer, the fix felt familiar: instrument it. Record the decision price and timestamp, the order submission time, and the fill price and time. Once those sit side by side, the gap between backtest and reality becomes a measurable number instead of a vague worry.

The lesson applies well beyond trading. If you can't measure where a system loses value, you can't fix it, you can only guess.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/measuring-slippage-and-latency-trading-stack/

#AlgorithmicTrading #QuantitativeFinance #TradingTechnology #Futures #Backtesting

---

## QUORA
**Answer this question:** Why do my live trading results differ so much from my backtest?

In my experience the most common cause is that the backtest assumes fills the real market never gave you. Two things drive most of the gap: slippage and latency.

Slippage is the difference between the price your strategy decided to trade at and the price you actually got filled at. Latency is the time that elapsed between that decision and the fill, which is the window in which the price can move against you. A backtest usually fills you at the signal price or the next bar's open, so it quietly assumes both are zero.

I ran into this in March 2024 with a mean-reversion strategy on micro E-mini futures through Interactive Brokers, running from a home server in Denver. The backtest looked good and live trading didn't match it. The frustrating part was that I couldn't say why, because I wasn't measuring anything.

Here is what I'd do:

1. Log four things for every trade: the decision price and timestamp, and the fill price and timestamp.
2. Calculate slippage per trade and look at the distribution, not just the average. Mean-reversion strategies often get hurt most when they trade into fast moves.
3. Break it down by time of day, since thin hours behave very differently from the open.
4. Feed those measured numbers back into the backtest as its slippage and delay assumptions, then rerun it.
5. Only after that, judge whether the strategy itself is the problem.

Other causes exist, such as overfitting, data errors and commission mistakes, but you can't separate them from execution costs until you've measured execution. If you want to see how I set up the measurement, I wrote it up here: https://siavashsed.github.io/tradingtechreview/measuring-slippage-and-latency-trading-stack/

The short version: measure first, then blame the strategy.
