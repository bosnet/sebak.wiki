
# Consensus Protocol

There are two protocols in `SEBAK`. One is `ISAAC` protocol for consensus and another is `Transaction Protocol` for sharing transactions.

## `ISAAC` Protocol
The `ISAAC` is a consensus protocol based on `PBFT`.

## Voting States
1. `INIT` - Proposed or received a ballot with transactions.

1. `SIGN` - Checked that the ballot is valid by itself.

1. `ACCEPT` - Checked that the ballot is valid by validators.

1. `ALL-CONFIRM` - Confirmed block with the valid transactions in the ballot.

## Voting Hole

1. `YES` - Agreed

1. `NO` - Disagreed

1. `EXP` - Expired

## Terms

* TIMEOUT_INIT - The timeout for `INIT` state. The default value is 2 sec.

* TIMEOUT_SIGN - The timeout for `SIGN` state. The default value is 2 sec.

* TIMEOUT_ACCEPT - The timeout for `ACCEPT` state. The default value is 2 sec.

* TIMEOUT_GATHER_TRANSACTIONS - The timeout for gathering transactions. This value is not configurable. It is calculated based on block time and proposed time. Please check [how-to-calculate-timeout-gather-transactions](how-to-calculate-timeout-gather-transactions) in detail.

* B(Voting State, Voting Hole) - A ballot with voting state and voting hole.

* B(H, S) - A ballot with H height and S state.

### Examples

* B(`INIT`, `YES`) - A ballot with voting state `INIT` and voting hole `YES`.

* B(`SIGN`, `NO`) - A ballot with voting state `INIT` and voting hole `NO`.

* B(`ACCEPT`, `EXP`) - A ballot with voting state `INIT` and voting hole `EXP`.

* B(H+1, `INIT`) - A ballot with H+1 height, `INIT` state.

## Voting Process

### Network Start
* At the beginning of the network, the genesis block is saved with block height 1 and round 0.
* The node start with `INIT` state, height 2 and round 0.

### `INIT`
1. The timer is set to TIMEOUT_INIT.
1. The steps to propose transactions are as follows.
   * If the node is [proposer](How-to-select-the-proposer) of this round broadcasts a B(`INIT`, `YES`),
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

### `ACCEPT`
1. The timer is reset to TIMEOUT_ACCEPT
1. Each node receives ballots and,
   * if the number of B(`ACCEPT`, `YES`) is greater than or equal to 2/3 of validators, the node goes to the next state.
   * if it is not possible to satisfy the above condition, the node goes back to `INIT` state with same height and round + 1. The specific case is,
      * even if the remaining votes are all B(`ACCEPT`, `YES`), when the number of B(`ACCEPT`, `YES`) does not exceed 2/3 of validators.
      * even if the remaining votes are all B(`ACCEPT`, `NO`), when the number of B(`ACCEPT`, `NO`) does not exceed 2/3 of validators.,
      1. The node goes back to `INIT` state with same height and round + 1
   * when the timer expires, the node goes back to `INIT` state with same height and round + 1

### `ALL-CONFIRM`
1. the node confirms and saves the block with proposed transactions even though it is empty.
1. the node filters [invalid transactions](How-to-check-a-ballot-is-valid#transaction-validation) in the transaction pool.
1. The node waits for TIMEOUT_GATHER_TRANSACTIONS to gather transactions for the next block.
   * TIMEOUT_GATHER_TRANSACTIONS is automated calculated
1. It goes to `INIT` state with height + 1 and round 0

## Transaction Protocol
1. [`Transaction Protocol`](How-transactions-are-shared) is a protocol for sharing transactions between the nodes.