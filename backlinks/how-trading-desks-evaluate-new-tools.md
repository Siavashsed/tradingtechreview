# Backlink content - Trading Desks Kill Most Tools in Week One. Here's How
**URL:** https://siavashsed.github.io/tradingtechreview/how-trading-desks-evaluate-new-tools/
**Generated:** 2026-12-06

---

## REDDIT
**Post to:** r/algotrading, r/Daytrading, r/quant
**Title:** What's the first thing you test when evaluating a new trading tool? Mine changed after a $1,200 mistake

A few years ago I paid $1,200 for a year of a backtesting platform because the equity curves looked gorgeous. Three weeks later, around 11 pm, I found it was silently filling limit orders in a way that real markets never would. Every result I'd trusted was inflated.

That taught me how professional desks approach new tools. They don't ask what it can do. They ask what happens when it fails at 9:31 on a Monday. So they try to break it first: feed it bad data, kill the connection mid-session, check what it does with partial fills, look for silent failures rather than loud ones. Loud failures are fine because you notice them. Quiet ones cost you money for months.

Since then my trial period for anything new is basically adversarial. I run it next to a source of truth, force edge cases, and only then look at features. Most tools I've tested don't survive the first week, and honestly that's the point of the week.

Curious what your first break-it test is. Do you replay a known ugly day, compare fills against live, something else? I'd like to steal a few ideas.

Full breakdown here: https://siavashsed.github.io/tradingtechreview/how-trading-desks-evaluate-new-tools/

---

## LINKEDIN
**Hook:** Professional trading desks don't evaluate tools by what they do well. They try to break them.

The first question a desk asks about new software is never "what can it do?" It's "what happens when it fails at 9:31 on a Monday?"

I learned this the slow way. In 2023 I paid $1,200 for a backtesting platform because its equity curves looked beautiful. Weeks later I discovered it was silently filling limit orders that would never have filled in a live market. Every result was flattering and wrong.

The pattern I see now: quiet failures are far more dangerous than loud ones. A crash gets fixed. A subtle data or execution error compounds for months before anyone notices.

So a sound evaluation is adversarial. Run the tool beside a trusted source of truth, feed it bad inputs, interrupt it mid-session, and inspect how it behaves at the edges before you ever admire the dashboard.

Most tools fail inside the first week. That's not a bad outcome. It's the process working.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/how-trading-desks-evaluate-new-tools/

#AlgorithmicTrading #TradingTechnology #QuantFinance #FinTech #RiskManagement

---

## QUORA
**Answer this question:** How do professional trading desks evaluate new trading software and tools?

Having moved from software engineering into full-time algorithmic trading, the biggest difference I've seen is this: professional desks evaluate tools by trying to break them, not by admiring their best features.

The core question isn't "what can it do?" It's "what happens when it fails?" Specifically, what happens at 9:31 on a busy Monday when data is messy, connections drop, and you have real money at risk.

Here's roughly how a sensible evaluation goes:

1. Run it in parallel with a source of truth. Compare its outputs, fills and numbers against something you already trust. Discrepancies show up fast.

2. Stress the edge cases. Bad ticks, missing data, partial fills, stale quotes, a dropped connection mid-order. Watch whether it fails loudly or silently.

3. Prefer loud failures. A tool that crashes and tells you is manageable. A tool that quietly produces plausible but wrong numbers is far more expensive.

4. Check how it handles recovery. After a failure, does it restore state correctly, or do you end up with orphaned orders and mismatched positions?

5. Only then look at features, speed and interface.

I learned this personally. I once paid $1,200 for a year of a backtesting platform because the equity curves looked fantastic, then found out it was silently filling limit orders unrealistically. Every backtest I'd trusted was inflated. A one-week adversarial trial would have caught it.

Most tools don't survive that first week, and that's a feature of the process, not a flaw. If you want a longer walkthrough, I wrote one up here: https://siavashsed.github.io/tradingtechreview/how-trading-desks-evaluate-new-tools/

The short version: test for failure first, features second.
