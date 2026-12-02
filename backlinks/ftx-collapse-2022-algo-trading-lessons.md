# Backlink content - FTX Collapsed in 9 Days. Your Trading Stack Should Have Seen It Coming
**URL:** https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-algo-trading-lessons/
**Generated:** 2026-12-02

---

## REDDIT
**Post to:** r/algotrading, r/CryptoCurrency, r/quant
**Title:** Did your monitoring catch FTX before the withdrawal screen did? Mine showed green on everything.

On the morning of Nov 8, 2022 I had about $38k of margin spread across three venues, and my dashboard showed green on every one. Latency fine, API up, fills clean, PnL tracking. None of that told me the one thing that mattered: whether I could actually get my money out.

Looking back, most of us had monitored execution risk obsessively and counterparty risk not at all. The checks were all about whether the venue was working, not whether the venue was solvent or whether withdrawals were still honored.

What I changed afterward was pretty simple. I added a withdrawal canary that moves a small amount off each venue on a schedule and alerts if it's slow or fails. I also track margin as a share of total capital per venue and cap it hard. Then I added alerts on things like abnormal stablecoin flows and native token price breaks, which were screaming well before the halt.

None of this is fancy, but a bot that trades perfectly on an exchange that can't pay you back is still a loss.

Curious what others here actually monitor for counterparty risk, or if it's still mostly a manual check for you. I wrote up the full timeline and the checks I'd build into a stack today. Full breakdown here: https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-algo-trading-lessons/

---

## LINKEDIN
**Hook:** My trading dashboard showed green on every venue the morning FTX began to fail.

On November 8, 2022, I had roughly $38,000 of margin across three exchanges. Every health check passed. Latency, uptime, fills, all fine.

The problem wasn't a bug in my code. It was a gap in what I chose to monitor. I had built systems to answer "is the venue working?" and never "can I get my capital back out?"

That's counterparty risk, and most automated trading stacks treat it as someone else's problem. The fix is unglamorous: scheduled test withdrawals as a canary, hard caps on capital held per venue, and alerts on stablecoin flows and native token moves that often move before any official announcement.

As an engineer, the lesson I took is that a system is only as reliable as the assumptions you never instrumented.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-algo-trading-lessons/

#AlgorithmicTrading #RiskManagement #QuantitativeFinance #TradingTechnology #CounterpartyRisk

---

## QUORA
**Answer this question:** How can algorithmic traders protect themselves from exchange collapses like FTX?

I'm a software engineer who now trades algorithmically full time, and I had about $38,000 of margin across three venues when FTX started failing in November 2022. My monitoring showed green everywhere, which is exactly the problem worth understanding.

Most trading systems monitor execution risk: latency, API errors, order rejections, slippage. Almost none monitor counterparty risk, meaning the chance that the venue holding your funds can't return them. A bot can run flawlessly on an exchange that is insolvent.

Here's what I'd build into any stack today.

1. Cap capital per venue. Decide the maximum share of your total capital that can sit on any one exchange, and enforce it automatically. Sweep excess margin to cold storage or a custodian you trust.

2. Run a withdrawal canary. On a schedule, withdraw a small amount from each venue and alert if it's delayed, fails, or needs unusual approvals. Slower withdrawals are often the earliest signal that something is wrong.

3. Watch the on-chain and market signals. Large stablecoin outflows from an exchange's wallets, a sharp break in its native token, and widening spreads on its own products all moved before the halt in the FTX case.

4. Separate trading from custody. Use only the margin you need for open positions and keep the rest elsewhere.

5. Plan the exit. Know in advance how you'd flatten positions and move funds if a venue went dark, and rehearse it.

None of this predicts a collapse precisely, but it shrinks the damage when one happens. If you want the longer timeline and the specific checks I'd add, I wrote it up here: https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-algo-trading-lessons/
