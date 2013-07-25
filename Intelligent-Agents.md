##  Specifications

- Trades every millisecond.
- Maintains an order book such that there is always one buy order and one sell order at each tick level from the best bid/ask price. Order book maintenance is done on a delay.
- The order book tick "width" is 20.
- Each order is for one stock.
- Makes decisions by looking at past data. The length of delay is specified by the user and the same for every agent. 
- Agent actions are determined by a threshold value related to the difference in total quantity at the best bid/ask.
- During the start-up period, the agent should just fill the book with one order at each required tick level.

## The Threshold
In the following examples, we will examine the case when there is a buy order surplus at the best bid/ask. The opposite happens when there is a sell order surplus.
- When the buy order surplus surpasses the threshold, the agent cancels an order at the best ask (sell order).
- If the best-ask gets depleted, the agent creates a new sell order at 10 ticks from the new buy price. The agent does not place a new order at the new best-buy price if there is a sell order surplus. Only after the surplus falls below the threshold does the agent place one.
- If the best-bid gets depleted, the agent creates a new buy order at 10 ticks from the new buy price. Again, the agent does not place a new order at the new best-sell price if there is still a buy order surplus. 
- If no depletion occurs and the surplus returns to normal, the agent places the order it cancelled before.

## Gotchas
- Cannot assume that the trade price changes by only 1 * TICK_SIZE per millisecond. 