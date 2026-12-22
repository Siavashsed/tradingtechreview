# Backlink content - Your Trading Bot Will Get the Same Alert Twice. Plan.
**URL:** https://siavashsed.github.io/tradingtechreview/tradingview-webhooks-to-exchange-orders/
**Generated:** 2026-12-22

---

## REDDIT
**Post to:** r/algotrading, r/TradingView, r/pinescript
**Title:** What does your webhook bot do when the same TradingView alert arrives twice?

A lot of webhook setups are built around the happy path: alert fires, server receives it, order goes to the exchange. That part is an evening of work. The harder question is what happens when a message is late, repeated or never arrives.

For duplicates, I'd treat every alert as something that may show up again. Build an ID from values that stay the same for one signal (strategy, symbol, side, bar time), and store it before sending the order. Don't use {{timenow}} in that ID, because a second firing can get a different value.

Also pass a client order ID to the exchange, but check how your exchange handles reuse. Some only reject a duplicate while the first order is still open, which does little for market orders that fill immediately.

And if the exchange request times out, don't blindly resend. Query the order first, since it may already have gone through.

How are others handling this? Database constraint, Redis key, or checking the position before every order?

Full breakdown here: https://siavashsed.github.io/tradingtechreview/tradingview-webhooks-to-exchange-orders/

---

## LINKEDIN
**Hook:** Your trading bot should expect to receive the same alert twice.

Connecting a TradingView alert to an exchange is fairly simple. A small server receives the webhook, validates it, signs the request and sends the order.

The real engineering starts when something goes wrong. A message can arrive late, arrive again or not arrive at all. An exchange request can time out after the order has already been accepted.

Three habits help. Give every signal a stable ID and record it before placing the order. After a timeout, check the order status before retrying. Regularly compare the position your bot expects with the one the exchange reports.

A working demo shows that an order can be sent. A dependable system also knows when not to send one.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/tradingview-webhooks-to-exchange-orders/

#AlgorithmicTrading #TradingView #Webhooks #TradingBots #SoftwareEngineering

---

## QUORA
**Answer this question:** How do I automatically send TradingView alerts to a crypto exchange as orders?

You point the alert's webhook at a server you control. The server checks the message, converts it into the exchange's order format, signs it with your API key and sends it.

Start with the alert. Send a small JSON message containing the strategy name, symbol, side, quantity, bar time and a secret token. Your server should reject anything with a missing field, a wrong token or an unexpected symbol. Never put exchange API keys in the alert itself, and disable withdrawal permission on the key your server uses.

Next, reply quickly. TradingView cancels a webhook request if your server takes more than about three seconds, so save the signal, acknowledge it and place the order in a separate worker.

Then plan for failure. Give each signal a unique ID and refuse to process the same one twice. If the exchange request times out, query the order before trying again, because it may already have been accepted. Reject signals that are too old to act on. Compare your bot's expected position with the exchange's actual position on a schedule, and alert yourself when they differ.

Finally, test on the exchange's testnet. Deliberately send duplicate, malformed and delayed messages, and restart the server in the middle of an order. Those tests tell you far more than one successful trade does.

I go through this setup in more detail here, if you want further reading: https://siavashsed.github.io/tradingtechreview/tradingview-webhooks-to-exchange-orders/

Start with very small size once you go live, and keep a manual way to stop the bot.

– Alex Turner
