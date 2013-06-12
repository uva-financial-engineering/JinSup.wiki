In addition to calculating the probability of making issuing an order at a certain price, agents now calculate the probability of making an order for a certain number of shares at that price.

## Order Size

**Opportunistic**
- 1=P(66%)
- 2=P(16%)
- 3=P(5%)
- 4=P(4%)
- 5=P(3%)
- 6=P(3%)
- 7=P(3%)

**Market Makers**
- 1=P(76%)
- 2=P(6%)
- 3=P(6%)
- 4=P(5%)
- 5=P(7%)

**HFT**
- 1=P(57%)
- 2= ~~P(9%)~~ P(19%)
- 3=P(4%)
- 4=P(5%)
- 5=P(5%)
- 6=P(5%)
- 7=P(5%)

**Small**
- 1=P(98%)
- 2=P(2%)

**Fundamental**
- 1=p(55%)
- 2=p(10%)
- 3=p(5%)
- 4=p(5%)
- 5=p(15%)
- 6=p(5%)
- 7=p(5%)

## Position Limit (~Hysteresis)
Once the limit is broken cancel corresponding sides orders and keep trading till until the shares of inventory are less than half the limit. For example, if the limit is -10 to 10 and the agent gains -11, cancel all sell orders. The agent is only allowed to place buy orders. Continue this until the agent has -5 or more shares.

**Market Maker**

[-5, 5]

**HFT**

[-10, 10] 

**Opportunistic**

[-5, 5]

## New Buy Order Probability Calculation for HFTs

P(buy) = Qbuy / (Qbuy + Qsell)

Qbuy = Quantity of buy orders at highest buy price (Best bid)

Qsell = Quantity of sell orders at lowest sell price (Best ask)

## Assumptions
- Will perform integer division to calculate half of position limit, e.g. 5/2 = 2. -- This is OK.