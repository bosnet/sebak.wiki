## Background
When a client generates a unfreezing transaction, it really affects the balance of account after X blocks.
This is the unfreezing feature.

## Solution
The transaction which withdraws from frozen account should be delayed until the target blockheight.
The transaction is stored in the blockchain and another action is taken after X blocks.
To do this;
1. The transaction from the frozen account to general account should be recognized as delayed transaction.
   To delay the transaction, a node which has a delayed transaction list puts the transaction into its own list.
2. When a proposer generate new block, a proposer should check its delayed transaction list. If the proposer finds the delayed transaction which should be activated because of expires, the proposer include the new transaction which refers the original transaction into the block and broadcast it.
3. All nodes which participated in the consensus validate the delayed transaction and execute.