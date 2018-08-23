
# Consensus Protocol

There are two protocols for consensus. One is `ISAAC` protocol and another is `Transaction Protocol`.

## `ISAAC` Protocol
The `ISAAC` is a consensus protocol based on `PBFT`.

## Voting States
1. `INIT` - Proposed or received a ballot with transactions.

1. `SIGN` - Checked that the ballot is valid by itself.

1. `ACCEPT` - Checked that the ballot is valid by validators.

1. `ALL-CONFIRM` - Confirmed block with the valid transactions in the ballot.

## Voting Hole

1. `YES` - Agree

1. `NO` - Disagree

1. `EXP` - Expired

## Terms

* TIMEOUT_INIT - The timeout for `INIT` state. The default value is 2 sec.

* TIMEOUT_SIGN - The timeout for `SIGN` state. The default value is 2 sec.

* TIMEOUT_ACCEPT - The timeout for `ACCEPT` state. The default value is 2 sec.

* TIMEOUT_GATHER_TRANSACTIONS - The timeout for gathering transactions. The default value is 2 sec.

* B(Voting State, Voting Hole) - A ballot with voting state and voting hole.

* B(H, S) - A ballot with H height and S state.

### Examples

* B(`INIT`, `YES`) - A ballot with voting state `INIT` and voting hole `YES`.

* B(`SIGN`, `NO`) - A ballot with voting state `INIT` and voting hole `NO`.

* B(`ACCEPT`, `EXP`) - A ballot with voting state `INIT` and voting hole `EXP`.

* B(H+1, `INIT`) - A ballot with H+1 height, `INIT` state.

## Voting Process

### Network Start
* At the beginning of the network, the genesis block is saved with block height 1.
* If the node has previous block, it goes `INIT`

### `INIT`
1. The block height is (the height of previous block) + 1.
1. The timer is set to TIMEOUT_INIT.
1. The steps to propose transactions are as follows.
   * If the node is [proposer](How-to-select-the-proposer) of this height broadcasts a B(`INIT`, `YES`),
      * The ballot includes valid transactions(only hashes) or empty transaction.
      * When it broadcasts the ballot, the node goes to the next state.
   * If the node is not proposer, it waits for and receive the B(`INIT`, `YES`).
      * When it receives the ballot, the node goes to the next state.
   * When the timer expires, the node goes to the next state.

### `SIGN`
1. The timer is reset to TIMEOUT_SIGN
1. The node checks [the proposed ballot is valid](How-to-check-a-ballot-is-valid).
   * If the proposed ballot is valid, the node broadcasts B(`SIGN`, `YES`).
   * If the proposed ballot is invalid, the node broadcasts B(`SIGN`, `NO`).
   * If the proposed ballot is empty, the node broadcasts B(`SIGN`, `EXP`).
1. Each node receives ballots and when,
   * the number of B(`SIGN`, `YES`) is greater than or equal to 2/3 of validators, the node broadcasts B(`ACCEPT`, `YES`).
   * the number of B(`SIGN`, `NO`) is greater than or equal to 2/3 of validators, the node broadcasts B(`ACCEPT`, `NO`).
   * it is not possible to satisfy the above two conditions, the node broadcasts B(`ACCEPT`, `EXP`). The specific case is,
      * even if the remaining votes are all B(`SIGN`, `YES`), when the number of B(`SIGN`, `YES`) does not exceed 2/3 of validators.
      * even if the remaining votes are all B(`SIGN`, `NO`), when the number of B(`SIGN`, `NO`) does not exceed 2/3 of validators.
   * When the timer expires, the node broadcasts B(`ACCEPT`, `EXP`).
1. The node goes to the next state.

### `ACCEPT` -> `ALL-CONFIRM`
1. The timer is reset to TIMEOUT_ACCEPT.
1. Each node receives ballots and when,
   * the number of B(`ACCEPT`, `YES`) is greater than or equal to 2/3 of validators,
      * The node confirms and saves the block with proposed transactions even though it is empty.
      * The node filters [invalid transactions](How-to-check-a-ballot-is-valid#transaction-validation) in the transaction pool.
   * If the number of B(`ACCEPT`, `NO`) is greater than or equal to 2/3 of validators or
   * Even if the remaining votes are all B(`ACCEPT`, `YES`), when the number of B(`ACCEPT`, `YES`) does not exceed 2/3 of validators or
   * Even if the remaining votes are all B(`ACCEPT`, `NO`), when the number of B(`ACCEPT`, `NO`) does not exceed 2/3 of validators,
      * The node confirms and saves the block with empty transactions.
1. The node waits for TIMEOUT_GATHER_TRANSACTIONS to gather transactions for the next block.
1. It goes back to `INIT`

## Transaction Protocol
1. [`Transaction Protocol`](How-transactions-are-shared) is a protocol for sharing transactions between the nodes.