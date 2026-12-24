# Backlink content - FTX's API Worked Fine Until $14.6 Billion of Doubt Arrived
**URL:** https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-api-trader-lessons/
**Generated:** 2026-12-24

---

## REDDIT
**Post to:** r/algotrading, r/CryptoTechnology, r/CryptoCurrency
**Title:** Does your bot's risk logic account for an exchange whose API looks healthy while withdrawals stall?

The FTX collapse is worth revisiting if you run anything automated, because it exposes a gap in how many of us monitor venues.

We tend to watch error rates, latency, websocket heartbeats and order rejects. All of those can look normal while the thing that matters, getting your money out, is breaking. A 200 response says the server answered. It says nothing about solvency.

Some checks I'd treat as first-class signals:

1. Time-in-pending for withdrawals, with an alert threshold
2. A small scheduled test withdrawal to confirm funds actually arrive
3. A hard cap on the balance held at any single venue
4. A kill switch that stops new orders and pulls idle funds when withdrawals slow
5. A manual runbook, because you may be doing this at 3 a.m.

The tradeoff is real: less capital parked on an exchange means less margin flexibility and more transfer friction. I'd still take that over finding out my only risk control was uptime monitoring.

What do you use as an early warning for counterparty risk? I wrote up more on this.

Full breakdown here: https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-api-trader-lessons/

---

## LINKEDIN
**Hook:** An exchange API can return 200s while your money is stuck.

In November 2022, FTX went from a report questioning Alameda's $14.6 billion balance sheet to a bankruptcy filing in nine days.

For anyone running automated strategies, the lesson goes beyond crypto. Most monitoring asks whether the system is responding. It rarely asks whether the counterparty can pay.

Those are different questions. Latency dashboards and healthy websocket feeds answer the first. Withdrawal completion times, exposure limits per venue and periodic test transfers help with the second.

Your code can be flawless and you can still lose funds because of where they sit. Treat counterparty risk as an engineering requirement, with alerts, thresholds and a runbook.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-api-trader-lessons/

#AlgorithmicTrading #RiskManagement #FinTech #CryptoTrading #SoftwareEngineering

---

## QUORA
**Answer this question:** What can algorithmic traders learn from the FTX collapse about exchange risk?

The main lesson is that technical health and financial health are separate things, and most trading bots only measure the first.

On November 2, 2022, CoinDesk reported on Alameda Research's balance sheet, which listed about $14.6 billion in assets, a large share tied to FTX's own FTT token. On November 6, Binance's CEO said Binance would sell its FTT holdings. Customers rushed to withdraw, withdrawals stalled, and FTX filed for bankruptcy on November 11.

A bot can receive valid REST responses and a steady websocket feed during a crisis like that. Neither tells you whether your balance is actually redeemable. So I'd build around that gap.

First, cap your exposure per venue. Decide the most you can afford to have frozen, and sweep anything above it.

Second, monitor withdrawals, not just orders. Track how long they stay pending compared with normal, and consider small scheduled test withdrawals.

Third, watch signals outside the API: abnormal stablecoin outflows, the exchange's own token falling sharply, and credible reporting about its balance sheet.

Fourth, write the response down in advance. Which conditions stop new orders? Which ones close positions and move funds? Deciding this calmly beats improvising in the middle of the night.

None of this removes the risk. Holding less on an exchange can raise your transfer costs and limit your margin, and an exit signal can be a false alarm. But an unnecessary withdrawal is usually far cheaper than a late one.

If you want more detail, I wrote about it here: https://siavashsed.github.io/tradingtechreview/ftx-collapse-2022-api-trader-lessons/

Alex Turner
