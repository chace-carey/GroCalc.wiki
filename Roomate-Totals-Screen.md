## UI 

![Roomate Totals Screen UI ](https://i.imgur.com/nwWXssU.png)

## Code 

![Roomate Totals Screen Code](https://i.imgur.com/3GeaQ1w.png)

### generateCosts function 

![generateCosts function code ](https://i.imgur.com/o9zzAB2.png)

This function takes each item and maps it to one or more "costs." A cost is a fragment of the total expense of an item that reflects what a single roomate owes for that item. For example, suppose we had an item called "bread" with a quantity of 1, a price of 2, and 2 roomates assigned to it. 2 costs would be generated, 1 for each roomate, and those costs would be for $1 each. This will bring each roomate's total up by $1.