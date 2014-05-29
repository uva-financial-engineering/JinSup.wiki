1. `Time`: time of the transaction in milliseconds. This times goes from 0 up to the length of the simulation.
2. `Agent ID`: unique identifier for the agent.
3. `Agent Type`: the type of agent. The possibilities are: 
 * Fundamental Buyer,
 * Fundamental Seller,
 * Market Maker,
 * Opportunistic,
 * Small Trader,
 * HFT,
 * Intelligent Agent.

 See more [here](https://github.com/uva-financial-engineering/JinSup/wiki/Poisson-Trading).
4. `Message`: aka action,
 * 1 = new order,
 * 2 = modification,
 * 3 = cancel,
 * 105 = trade.
 
 These were the codes used in another tool to see how well JinSup emulated the E-mini market.
5. `Buy/Sell`: 1 for Buy and 2 for Sell.
6. `Order ID`: unique identifier for the order. One or more transactions may share the same order ID.
7. `Original Quantity`: the quantity of shares to be bought or sold. 
8. `Price`: price of share.
9. `Type`: either limit or market. 
10. `Leaves Quantity`: how many of the original quantity were left unfulfilled. Hence,
 * `Leaves Quantity` <= `Original Quantity`.
 * If `Leaves Quantity` = `Original Quantity`, then there was no trade.
 * If `Leaves Quantity` = 0, then the order was completed.
11. `Trade Price`: the price at which the transaction occurred.
12. `Quantity Filled`: how many units out of the `Original Quantity` were fulfilled in this transaction.
13. `Aggressor`: Only for traded orders. Y if the corresponding agent initiated the trade by crossing the best bid/ask threshold, N otherwise.
14. `Trade Match ID`: Unique identifier for the trade. Simply the number of milliseconds since the Unix Epoch.