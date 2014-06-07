1. `Time`: time of the transaction in milliseconds. This times goes from 0 up to the length of the simulation.
2. `Best Bid Price`: The highest priced buy order in Dollars.
3. `Best Ask Price`: The lowest priced sell order in Dollars.
4. `Agent ID`: unique identifier for the agent.
5. `Agent Type`: the type of agent. The possibilities are: 
 * Fundamental Buyer,
 * Fundamental Seller,
 * Market Maker,
 * Opportunistic,
 * Small Trader,
 * HFT,
 * Intelligent Agent.

 See more [here](https://github.com/uva-financial-engineering/JinSup/wiki/Poisson-Trading).
6. `Message`: aka action,
 * 1 = new order,
 * 2 = modification,
 * 3 = cancel,
 * 105 = trade.
 
 These were the codes used in another tool to see how well JinSup emulated the E-mini market.
7. `Buy/Sell`: 1 for Buy and 2 for Sell.
8. `Order ID`: unique identifier for the order. One or more transactions may share the same order ID.
9. `Original Quantity`: the quantity of shares to be bought or sold. 
10. `Price`: price of share in Dollars.
11. `Type`: either limit or market. 
12. `Leaves Quantity`: how many of the original quantity were left unfulfilled. Hence,
 * `Leaves Quantity` <= `Original Quantity`.
 * If `Leaves Quantity` = `Original Quantity`, then there was no trade.
 * If `Leaves Quantity` = 0, then the order was completed.
13. `Trade Price`: the price at which the transaction occurred.
14. `Quantity Filled`: how many units out of the `Original Quantity` were fulfilled in this transaction.
15. `Aggressor`: Only for traded orders. Y if the corresponding agent initiated the trade by crossing the best bid/ask threshold, N otherwise.
16. `Trade Match ID`: Unique identifier for the trade. Simply the number of milliseconds since the Unix Epoch.