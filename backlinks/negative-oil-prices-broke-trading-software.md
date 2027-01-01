# Backlink content - Oil Hit Minus $37.63, and Trading Software Wasn't Ready
**URL:** https://siavashsed.github.io/tradingtechreview/negative-oil-prices-broke-trading-software/
**Generated:** 2027-01-01

---

## REDDIT
**Post to:** r/algotrading, r/FuturesTrading, r/Commodities
**Title:** Does your trading code still assume price can't go below zero?

April 20, 2020 is still one of the most useful test cases I know. May WTI settled at -$37.63, and parts of the trading chain weren't built to handle a negative number.

The lesson goes beyond oil. A "price > 0" check looks like sensible data hygiene until the market legitimately breaks it. Then your logger, risk check or order validator can fail at the moment you need it most.

Places worth auditing:

- asserts and input filters that reject non-positive prices as bad ticks
- log returns, which are undefined across zero
- position sizing that divides by price
- percentage-based stops and collars
- database constraints and UI fields that don't accept a minus sign
- option models that assume lognormal prices (CME switched to Bachelier for some energy options that April)

A cheap test is to replay a session with zero and negative prices through your whole stack, including alerts and P&L, and see what breaks or silently drops data. Silent drops worry me more than crashes.

What other "impossible" values have bitten you?

Full breakdown here: https://siavashsed.github.io/tradingtechreview/negative-oil-prices-broke-trading-software/

---

## LINKEDIN
**Hook:** On April 20, 2020, a barrel of oil settled at minus $37.63.

Markets were under extreme stress that day. Some trading software had an extra problem: it still treated zero as the floor.

That floor was never a law of markets. It was an assumption typed into code, and it can hide in validation rules, risk checks, charting, margin math and database constraints.

The takeaway for anyone building trading systems is to separate "this value is unusual" from "this value is impossible." Unusual data should raise an alert and keep flowing. Rejecting it can leave you blind while you still hold the position.

Test the whole chain with zero and negative prices, not only the strategy logic. One component that can't read a minus sign is enough to cause trouble.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/negative-oil-prices-broke-trading-software/

#AlgorithmicTrading #TradingTechnology #RiskManagement #SoftwareEngineering #CrudeOil

---

## QUORA
**Answer this question:** Why did negative oil prices break trading software in April 2020?

Because a lot of code assumed a price could never be zero or lower.

On April 20, 2020, the May WTI crude futures contract settled at -$37.63 a barrel. The contract was a day from expiry, and it is physically delivered at Cushing, Oklahoma. Demand had collapsed during the pandemic and storage was filling up. Traders still holding long positions, with nowhere to put the oil, were willing to pay someone to take the contracts off their hands.

For software, this was a serious edge case. A positive-price assumption can sit in many places: input validation that throws out "bad" ticks, order entry fields that won't accept a minus sign, margin calculations, charting, and logarithmic returns, which can't be computed for a negative price. Option models built on lognormal prices have the same limitation, which is why CME moved certain energy options to the Bachelier model that month.

The consequences were real. Interactive Brokers reported that its systems did not properly handle negative prices, and it took a loss of roughly $100 million covering customer losses.

The broader engineering lesson is to distinguish improbable values from invalid ones. A strange price should trigger a warning and perhaps pause new orders, but the system should still record it, display it and calculate exposure correctly. It is also worth replaying negative-price scenarios through every component, including logging, alerts and reconciliation.

If you want more on the software side, I wrote about it here: https://siavashsed.github.io/tradingtechreview/negative-oil-prices-broke-trading-software/

- Alex Turner
