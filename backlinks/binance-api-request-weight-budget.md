# Backlink content - Your Binance Bot Got Banned at 75 Calls. Here's Why.
**URL:** https://siavashsed.github.io/tradingtechreview/binance-api-request-weight-budget/
**Generated:** 2026-12-28

---

## REDDIT
**Post to:** r/algotrading, r/binance, r/Python
**Title:** Are you budgeting Binance request weight, or only counting calls?

Something that catches people out with the Binance spot API: the limit that usually bites market data scripts is request weight, not the number of calls.

The all-symbols 24hr ticker costs 80 weight. With a 6,000 per minute allowance, 75 calls uses all of it. Poll it twice a second and you're out in under 40 seconds. You get a 429, and if your retry loop keeps hammering, that can turn into a 418 IP ban.

What helps:

* Stream live market data over WebSockets instead of polling
* Keep REST for things streams can't give you
* Read the X-MBX-USED-WEIGHT-1M header on every response and slow down before you hit the ceiling
* On a 429, wait for as long as Retry-After says

Also remember the limit is per IP, so several bots on one server share the same budget. A scanner can easily starve the script that manages your orders.

How are you handling this? A central rate limiter, or per-script throttling?

Full breakdown here: https://siavashsed.github.io/tradingtechreview/binance-api-request-weight-budget/

---

## LINKEDIN
**Hook:** Just 75 API calls can use up a full minute of Binance's request allowance.

Binance's spot API limits you by request weight, and some calls are far more expensive than others. The all-symbols 24-hour ticker costs 80 weight against a 6,000 per minute budget.

Poll it twice a second and your scanner is rate-limited in under 40 seconds. Keep retrying through the warnings and you risk an IP ban.

The fix is architectural. Stream market data over WebSockets, save REST for what streams can't provide, and check the used-weight header on every response. When you get a 429, back off for the time Binance tells you to.

The broader lesson applies to any API integration: treat rate limits as a budget you design around from the start, not an error you handle later.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/binance-api-request-weight-budget/

#AlgorithmicTrading #Binance #APIIntegration #Python #TradingTechnology

---

## QUORA
**Answer this question:** How do I connect to the Binance API without getting rate-limited or IP banned?

The key is to understand that Binance measures request weight, not just the number of requests. Each REST endpoint has a cost, and your IP has a budget per minute. On the spot API that budget is 6,000, while the all-symbols 24-hour ticker costs 80. Just 75 of those calls will use the whole minute.

I learned this at about 2 a.m. with a Python script that requested that ticker twice a second. It burned through the allowance in under 40 seconds.

Here is what I recommend:

1. **Stream market data.** Use WebSockets for prices, candles, trades and order book updates. Don't poll REST for data that Binance will push to you.

2. **Keep REST for what needs it.** Historical candles, initial snapshots and account checks are typical examples. Cache anything that rarely changes, such as exchange information.

3. **Track your used weight.** Responses include the X-MBX-USED-WEIGHT-1M header. Read it and slow down well before the limit. Leaving a safety margin of around 20% is a sensible starting point.

4. **Respect 429 responses.** Stop and wait for the number of seconds in the Retry-After header. Continuing to send requests can lead to a 418 response, which means your IP is banned. Bans get longer for repeat offenders, from two minutes up to three days.

5. **Share one budget.** Limits apply per IP, not per API key, so multiple scripts on one machine should coordinate through a single rate limiter.

Futures endpoints have their own limits and weights, so check the current documentation for the product you're using.

For more detail on budgeting weight, I wrote this up here: https://siavashsed.github.io/tradingtechreview/binance-api-request-weight-budget/

Alex Turner
