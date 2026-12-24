# Backlink content - Kelly Said Bet 312%. Your Position Sizer Needs a Veto
**URL:** https://siavashsed.github.io/tradingtechreview/position-sizing-python-kelly-volatility/
**Generated:** 2026-12-24

---

## REDDIT
**Post to:** r/algotrading, r/quantfinance, r/Daytrading
**Title:** Do you let Kelly set your position size, or only cap it?

A lesson from my own sizing code: I once passed risk_pct=2 instead of 0.02 on a $50,000 paper account. The script didn't complain. It just calculated an order 100x bigger than I intended.

That changed how I think about sizing. The formula matters, but so does what's allowed to overrule it.

Kelly is a good example. With the continuous version, an estimated 8% excess return and 16% volatility gives about 312% exposure. Cut the return estimate to 4% and it drops to about 156%. Expected return is very hard to estimate, yet it can swing your size enormously.

My approach now:

1. Fixed fractional as the default
2. Volatility targeting to adjust exposure
3. Kelly only as a ceiling, never as the order size
4. Hard checks that reject absurd inputs and oversized orders

Curious how others handle this. Do you use half or quarter Kelly, a max notional limit, or something else? I wrote up my version in more detail.

Full breakdown here: https://siavashsed.github.io/tradingtechreview/position-sizing-python-kelly-volatility/

---

## LINKEDIN
**Hook:** One wrong decimal can make your trading script size a position 100x too large.

I passed risk_pct=2 instead of 0.02 on a $50,000 paper account. My script accepted it without complaint. It was paper money, but the lesson was real.

A position sizer shouldn't just calculate. It should be able to refuse.

The same applies to the Kelly criterion. It depends heavily on your estimate of expected return, which is often the least reliable number you have. A confident formula built on a shaky input can recommend serious leverage.

My order of authority: fixed fractional sizing as the default, volatility targeting to adjust exposure, Kelly only as a ceiling, and input checks with hard limits that can veto any of them.

Read the full analysis → https://siavashsed.github.io/tradingtechreview/position-sizing-python-kelly-volatility/

#AlgorithmicTrading #Python #RiskManagement #QuantFinance #PositionSizing

---

## QUORA
**Answer this question:** Should I use the Kelly criterion for position sizing in algorithmic trading?

Use it, but as an upper limit and not as the thing that picks your trade size.

Kelly tells you the bet size that maximizes long-run growth, assuming you know your edge. In trading, you don't. You estimate it from a backtest or a limited trade history.

The continuous version is roughly expected excess return divided by variance. With an 8% expected excess return and 16% volatility, that is 0.08 / 0.0256, or about 312% exposure. If the true return is 4%, the figure falls to about 156%. Had you traded the first number, you would be running at full Kelly times two, where expected long-run growth above the risk-free rate drops to roughly zero, with brutal drawdowns along the way.

Here is the structure I prefer:

**1. Fixed fractional as the default.** Risk a set share of equity per trade. On a $50,000 account, 1% risk is $500. With a $2 stop distance, that is 250 shares.

**2. Volatility targeting to adjust.** Scale exposure by target volatility divided by recent realized volatility, so you take less when markets get wild. Set a maximum, because a very calm period can push the multiplier too high.

**3. Kelly as a ceiling.** Calculate it, apply a fraction such as a quarter or half, and never let the order exceed it. If Kelly is zero or negative, don't take the trade.

**4. A veto layer.** Reject bad inputs and cap order value. I once entered risk_pct=2 instead of 0.02 on a paper account, and my code went along with an order 100 times larger than intended.

Stops can gap, so actual losses may exceed your planned risk. For more on the Python side, I wrote about it here: https://siavashsed.github.io/tradingtechreview/position-sizing-python-kelly-volatility/

— Alex Turner
