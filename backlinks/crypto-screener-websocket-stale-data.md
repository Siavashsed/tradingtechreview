# Backlink content - Your Crypto Screener Is Lying If One Socket Goes Quiet
**URL:** https://siavashsed.github.io/tradingtechreview/crypto-screener-websocket-stale-data/
**Generated:** 2026-12-30

---

## REDDIT
**Post to:** r/algotrading, r/CryptoCurrency, r/webdev
**Title:** How do you detect stale data when your WebSocket still looks connected?

Something that bit me while running a real-time crypto screener: a connected socket doesn't mean current data.

At 2:40 a.m. on a Tuesday, my screener had a mid-cap perpetual sitting calmly at the top of the momentum list. The exchange chart disagreed. The screener was still ranking old state as if it were live.

The trap is that filters running on a timer will happily evaluate whatever is in memory. A frozen value doesn't throw an error. It just looks like a quiet market.

What I'd suggest checking:

1. Track last update time per symbol, not only per connection
2. Treat ping/pong as proof the pipe is open, not that every subscription is delivering
3. Set staleness limits by stream type and liquidity, since some pairs are naturally quiet
4. Exclude stale symbols from rankings instead of showing their last value
5. After reconnecting, resubscribe and rebuild state from a REST snapshot where needed

How are you all handling this? Fixed timeouts, or something adaptive per symbol?

Full breakdown here: https://siavashsed.github.io/tradingtechreview/crypto-screener-websocket-stale-data/

---

## LINKEDIN
**Hook:** A connected WebSocket can still feed your crypto screener stale data.

I learned this at 2:40 a.m. on a Tuesday. My screener showed a mid-cap perpetual sitting calmly at the top of my momentum list. The exchange chart told a different story.

The design is simple: hold a few long-lived exchange connections, keep the latest state for each symbol in memory, and run filters on a timer. The catch is that those filters can't tell an old value from a current one unless you make them.

Silence is ambiguous. It might be a quiet market, a dropped subscription or a stalled connection. So track freshness per symbol, and keep anything past its limit out of your rankings.

In real-time systems, every value needs an age as well as a number.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/crypto-screener-websocket-stale-data/

#AlgorithmicTrading #CryptoTrading #WebSockets #SoftwareEngineering #RealTimeData

---

## QUORA
**Answer this question:** How do I know if the data in my real-time crypto screener is stale when using WebSockets?

Don't rely on the connection status. An open socket tells you the pipe exists, not that every symbol on it is still being updated. Since one connection often carries many subscriptions, one stream can go quiet while the others keep flowing and everything looks healthy.

Here is the approach I recommend.

First, timestamp every update per symbol and per stream. Record both the exchange's event time, if provided, and your own receive time. Use a monotonic clock to measure how long it has been since the last message, and compare exchange time with your synchronized wall clock to spot delayed delivery.

Second, define what "too old" means for each stream. A busy BTC trade feed going silent for several seconds is worth investigating. A thin altcoin may simply have no trades. Check the exchange's documented push frequency, because some channels send on a schedule and others only when something changes.

Third, make your filters respect freshness. Before ranking a symbol, check its age. If it exceeds the limit, exclude it or clearly mark it as stale. Never let an old price quietly compete with live ones.

Fourth, plan recovery. Use heartbeats to catch dead connections. When a stream stalls, resubscribe or reconnect with backoff, then fetch a REST snapshot where your data requires one. Order books in particular need to be rebuilt according to the exchange's sequencing rules.

Finally, test it. Deliberately block updates for one symbol while leaving the connection open, and confirm your screener notices.

For additional reading, I wrote about this failure here: https://siavashsed.github.io/tradingtechreview/crypto-screener-websocket-stale-data/

– Alex Turner
