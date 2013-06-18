### New order speed:
- Fundamental Buyers & Sellers random Poisson 80 seconds
- Market Makers random Poisson 6 seconds
- HFT random Poisson 0.6 seconds
- Small Traders random Poisson 3000 seconds
- Opportunistic random Poisson 60 seconds

### Cancellation order speed
- Fundamental Buyers & Sellers random Poisson 60 seconds
- Market Makers random Poisson 2 seconds
- HFT random Poisson 0.4 seconds
- Small Traders random Poisson 1000 seconds
- Opportunistic random Poisson 40 seconds

### Order Placement
**Small Trader**
Probability(buy order) = 50%
Market order 20% of the time
- 1 tick of last Trade price (11 % of the time)
- 2 tick of last Trade price (9 % of the time)
- 3 tick of last Trade price (7 % of the time)
- 4 tick of last Trade price (7 % of the time)
- 5 tick of last Trade price (7 % of the time)
- 6 tick of last Trade price (7 % of the time)
- 7 tick of last Trade price (5 % of the time)
- 8 tick of last Trade price (5 % of the time)
- 9 tick of last Trade price (10 % of the time)
- 10 tick of last Trade price (12 % of the time)

***

**Fundamental Buyer/seller**
Buyers only buy sellers only sell

Market order 14% of the time
- 1 tick of last Trade price (27 % of the time)
- 2 tick of last Trade price (11 % of the time)
- 3 tick of last Trade price (9 % of the time)
- 4 tick of last Trade price (7 % of the time)
- 5 tick of last Trade price (7 % of the time)
- 6 tick of last Trade price (7 % of the time)
- 7 tick of last Trade price (5 % of the time)
- 8 tick of last Trade price (5 % of the time)
- 9 tick of last Trade price (5 % of the time)
- 10 tick of last Trade price (3 % of the time)

***


**Market Maker**
Price
Market Order 30%
- 1 tick off last trade 18%
- 2 tick off last trade 12%
- 3 tick off last trade 7%
- 4 tick off last trade 6%
- 5 tick off last trade 5%
- 6 tick off last trade 4%
- 7 tick off last trade 4%
- 8 tick off last trade 4%
- 9 tick off last trade 3%
- 10 tick off last trade 7%

Probability buy v. sell

Best Buy Order /(Best Buy Order + Best Sell Order)
If above equation equal
- 1 -10% -P(buy) = 10%
- 11-20%-P(buy) = 20%
- 21-30%-P(buy) = 30%
- 31-40%-P(buy) = 40%
- 41-50%-P(buy) = 50%
- 51-60%-P(buy) = 60%
- 61-70%-P(buy) = 70%
- 71-80%-P(buy) = 80%
- 81-90%  -P(buy) = 90%

If  Shares own 10 cancel all buys and P(buy) =  0% 
If shares own -10 cancel all sell and P(buy) =  100%

***

**HFT**
Price
Market Order 2%
- 1 tick off last trade 15%
- 2 tick off last trade 20%
- 3 tick off last trade 15%
- 4 tick off last trade 15%
- 5 tick off last trade 15%
- 6 tick off last trade 13%
- 7 tick off last trade 5%

Probability buy v. sell

Best Buy Order /(Best Buy Order + Best Sell Order)
If above equation equal
- 1 -10% -P(buy) = 10%
- 11-20%-P(buy) = 20%
- 21-30%-P(buy) = 30%
- 31-40%-P(buy) = 40%
- 41-50%-P(buy) = 50%
- 51-60%-P(buy) = 60%
- 61-70%-P(buy) = 70%
- 71-80%-P(buy) = 80%
- 81-90%  -P(buy) = 90%

If  Shares own 20 cancel all buys and P(buy) =  0% 
If shares own -20 cancel all sell and P(buy) =  100%


***


**Opportunistic**
Price
Market Order 35%
- 1 tick off last trade 20%
- 2 tick off last trade 5%
- 3 tick off last trade 5%
- 4 tick off last trade 5%
- 5 tick off last trade 5%
- 6 tick off last trade 5%
- 7 tick off last trade 5%
- 8 tick off last trade 5%
- 9 tick off last trade 6%
- 10 tick off last trade 4%

~~P(buy0) = 50%
P(buy2) = P(buy1) + UniformRandomDist [20- P(buy1), P(buy1)-80]~~

P(buy2) = P(buy1) + UniformRandomDist [-20, 20]
P(buy2) can be no lower than 20
P(buy2) can be no higher than 80



Assumptions:
-------------------------------------------------
- ~~Order cancellations are done randomly. --This is OK.~~ Oldest orders will be cancelled first.
- Market orders are made for only 1 stock.
- ~~Small traders only submit buy orders.~~
- If there are no appropriate orders to fill a market order, it gets canceled (need to check this).

Agent Distribution:
-------------------------------------------------
- Fundamental Buyer: 84
- Fundamental Seller: 84
- Market Maker: 19
- Opportunistic: ~~385~~ 96
- Small Trader: 421
- HFT: 6
- Total - ~~999~~ **710**

Other:
-------------------------------------------------
- 2013-5-30: The first cancellation time for agents should be startupTime + cancellationRate.
- 2013-6-2: Double order creation frequency for all agents except for HFT in order to stop depletion.
- 2013-6-4: Buy probability should be the same across all opportunistic traders. The probability should be calculated approximately every five minutes (poisson). This acts as a news feed for these traders.
