## EastWest Inventory Analysis

EastWest is a branded apparel and merchandise agency that manages thousands of custom items for its clients. In this project, you’ll analyze real inventory transaction data to understand product flow, detect stock-outs, and evaluate how well the company’s current forecasting and reordering strategy performs.

Your goal is to help EastWest evaluate whether their current inventory planning approach is effective and whether alternative methods might lead to better decisions.

**Understanding the Data**  
Inventory levels change over time as products are ordered, allocated to customers, and shipped. The TransactionType column captures these movements:  
* Allocate: Created when a customer order reserves inventory.  
    * This increases the QuantityAllocated value for that product.  
* Fulfilled: Created when a product is actually shipped to the customer.  
    * This decreases the QuantityOnHand.  
    * Each Fulfilled row is paired with an Allocation Adjustment row, which decreases Quantity Allocated.

You’ll use these transactions to reconstruct product flows, identify stock-outs, and compute demand trends over time.

**Key Questions to Answer**
1. Stock-Out Behavior: A stock-out occurs when QuantityOnHand becomes 0 for a product.  
* How frequently do stock-outs occur across products?  
* When they do occur, how long do they typically last? (i.e., time from hitting zero until inventory is replenished)  
* After a stock-out begins, how quickly does a reorder usually happen?  
* Once reordered, how long does it take for the product to be back in stock?

2. Target Inventory Levels: EastWest’s general stocking policy is to have 3 months on hand for domestically sourced items and 6 months on hand for imported items. You can use the IsImport field to determine which category a product belongs to.  
Evaluate:  
* Which items stay close to these targets?  
* Which are chronically overstocked or understocked?

3. Evaluating the Forecasting and Reorder Strategy: The procurement team currently uses a 12-month rolling average of past demand to forecast future usage. When the inventory level falls below 2 months on hand, based on dividing QuantityOnHand by the 12-month rolling average demand, a reorder is triggered.  

Your tasks:  
* How accurately does the 12-month moving average predict the next 30 days of actual demand?  
* Does a shorter window (e.g., 9 months, 6 months, or 3 months) produce a forecast that more closely matches upcoming demand?  
* Which forecasting window minimizes overstock (too much inventory) and understock (running out)?  