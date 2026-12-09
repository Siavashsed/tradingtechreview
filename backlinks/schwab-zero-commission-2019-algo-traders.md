# Backlink content - Schwab Killed the $4.95 Trade in 2019. Algo Traders Should Worry
**URL:** https://siavashsed.github.io/tradingtechreview/schwab-zero-commission-2019-algo-traders/
**Generated:** 2026-12-09

---

## REDDIT
**Post to:** r/algotrading, r/Daytrading, r/Schwab
**Title:** Commission-free trading didn't remove the cost for algo traders, it just moved it. Anyone else measure this?

I run a small mean-reversion bot on liquid ETFs. My March 2019 statement showed about $312 in commissions across 63 fills, all at $4.95 a ticket. When Schwab went to zero on October 1, 2019, my first reaction was relief. My second, a few weeks later, was suspicion.

The fee didn't vanish, it got harder to see. Instead of a line item, the cost now lives in routing, payment for order flow, and the spread you actually get filled at. For a human placing a few trades a month, that's probably a fine trade. For a strategy that fires dozens of small orders where the edge per trade is a few basis points, a fraction of a cent of slippage can matter more than the old $4.95 ever did.

What changed for me was how I evaluate a broker. I stopped asking 'what's the commission' and started logging fill price against the midpoint at the time of order, per venue, over a few hundred fills. Commission was visible and easy to model. Execution quality isn't, unless you measure it yourself.

Curious whether others here track effective spread or price improvement on their own fills, and what sample size you needed before trusting the numbers.

Full breakdown here: https://siavashsed.github.io/tradingtechreview/schwab-zero-commission-2019-algo-traders/

---

## LINKEDIN
**Hook:** Zero-commission trading didn't remove the cost. It hid it somewhere harder to measure.

On October 1, 2019, Schwab dropped equity commissions to zero. For most retail investors, that was simply good news.

For anyone running code against a broker API, it was more complicated. My March 2019 statement showed $312 in commissions across 63 fills at $4.95 each. That cost was visible, predictable, and easy to put in a backtest.

After the change, the cost moved into execution: routing decisions, order flow arrangements, and the spread at the moment of fill. For a strategy with a few basis points of edge per trade, that difference is material.

The practical lesson was to stop comparing brokers by sticker price and start measuring fills against the midpoint myself. A free trade only helps if the fill is good.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/schwab-zero-commission-2019-algo-traders/

#AlgorithmicTrading #QuantitativeFinance #TradingTechnology #Fintech #MarketStructure

---

## QUORA
**Answer this question:** How did zero-commission trading affect algorithmic traders?

It helped on paper and complicated things in practice. I'm a software engineer who now trades algorithmically full time, and I felt this change directly.

Before October 2019, my bot's costs were easy to model. In March 2019 I paid about $312 in commissions across 63 fills, a flat $4.95 per ticket. That number went straight into the backtest and I could size positions around it.

When Schwab and the other major brokers went to zero, the explicit fee disappeared, but the cost didn't. It shifted into places that are much harder to see:

1. Execution quality. Where your order is routed and how it's filled determines the real price you pay.
2. Spread and slippage. A fraction of a cent per share is invisible to a casual investor but can wipe out the edge on a high-frequency, low-margin strategy.
3. Order flow arrangements. Brokers earn revenue from routing, so your incentives and theirs aren't perfectly aligned.

For someone placing a handful of trades a month, this is almost certainly a net win. For an algorithm that places many small orders, the math can go either way, and you only know by measuring.

What I do now is log my fill price against the midpoint at the moment of order, broken down by venue, across a few hundred fills before drawing conclusions. Fewer than that and the noise swamps the signal.

I'd also stop thinking of commission as the main comparison point between brokers. API reliability, rate limits, data quality, and fill quality usually matter more for automated strategies than a few dollars per ticket.

I wrote up my full reasoning and numbers here if you want more detail: https://siavashsed.github.io/tradingtechreview/schwab-zero-commission-2019-algo-traders/

The short version: free commissions are real, but free execution isn't guaranteed, and algo traders should measure rather than assume.
