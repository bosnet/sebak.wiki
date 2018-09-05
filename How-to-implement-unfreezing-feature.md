## Background
When a client generates a unfreezing transaction, it really affects the balance of account after some period.
This is the unfreezing feature.

## Solution
The transaction which withdraws from frozen account should be delayed until the target blockheight.
To do this;
1. The transaction from the frozen account to general account should be recognized as delayed transaction.
   To delay the transaction, a node which has a delayed transaction list puts the transaction into its own list.
2. Each proposers should check its delayed transaction list for every blockheight. If it finds the delayed transaction which should be activated because of expires, the proposer generate new transaction which refers the original transaction and include it in the block.
3. All nodes which participated in the consensus validate the delayed transaction and execute.