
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

1. `NIL` - Empty transactions or timeout

## Terms

* TIMEOUT_INIT - The timeout for `INIT` state. The default value is 2 sec.

* TIMEOUT_SIGN - The timeout for `SIGN` state. The default value is 2 sec.

* TIMEOUT_ACCEPT - The timeout for `ACCEPT` state. The default value is 2 sec.

* TIMEOUT_GATHER_TRANSACTIONS - The timeout for gathering transactions. The default value is 2 sec.

* B(Voting State, Voting Hole) - A ballot with voting state and voting hole.

* B(H, R, S) - A ballot with H height, R round and S state.

* N(H, R, S) - A node with H height, R round and S state.

### Examples

* B(`INIT`, `YES`) - A ballot with voting state `INIT` and voting hole `YES`.

* B(`SIGN`, `NO`) - A ballot with voting state `INIT` and voting hole `NO`.

* B(`ACCEPT`, `NIL`) - A ballot with voting state `INIT` and voting hole `NIL`.

* B(H+1, R, `INIT`) - A ballot with H+1 height, R round and `INIT` state.

* N(H, R+1, `SIGN`) - A node with H height, R+1 round and `SIGN` state.

## Voting Process

### Network Start
* At the beginning of the network, the genesis block is saved with zero block height and zero round.
* If the node has previous block, it goes `INIT`

### `INIT`
1. The block height is (the height of previous block) + 1 and the round number is zero.
1. The node sets the `INIT` timer to TIMEOUT_INIT.
1. Propose transactions state proceeds as follows.
   * [The proposer](How-to-select-the-proposer) of this round broadcasts a B(`INIT`, `YES`).
       * The ballot includes valid transaction hashes.
   * The other nodes wait for and receive the B(`INIT`, `YES`).
   * If the timer expires, the node goes to the next state with B(`INIT`, `NIL`).
1. Assume that all nodes have the proposed transactions(include `NIL`).
1. The `INIT` timer is removed and the node goes to the next state.

### `SIGN`
1. The node sets the `SIGN` timer to TIMEOUT_SIGN.
1. Whenever the timer expires in following state, the node broadcasts B(`SIGN`, `NIL`) and goes to the next state.
1. The node checks [the ballot is valid](How-to-check-a-ballot-is-valid).
   * If the ballot is valid, the node broadcasts B(`SIGN`, `YES`).
   * If the ballot is invalid, the node broadcasts B(`SIGN`, `NO`).
   * If the ballot is `NIL`, the node broadcasts B(`SIGN`, `NIL`).
1. Each node receives ballots and goes to the next state when,
   * the number of B(`SIGN`, `YES`) is greater than or equal to 2/3 of validators.
   * the number of B(`SIGN`, `NIL`) is greater than 1/3 of validators.
   * the number of B(`SIGN`, `NO`) and B(`SIGN`, `NIL`) is greater than 1/3 of validators.

### `ACCEPT`
1. The node sets the `ACCEPT` timer to TIMEOUT_ACCEPT.
1. If the number of,
   * B(`SIGN`, `YES`) is greater than or equal to 2/3 of validators, the next ballot is B(`ACCEPT`, `YES`).
   * B(`SIGN`, `NIL`) is greater than 1/3 of validators, the next ballot is B(`ACCEPT`, `NIL`).
   * B(`SIGN`, `NO`) and B(`SIGN`, `NIL`) is greater than 1/3 of validators, the next ballot is B(`ACCEPT`, `NO`).
1. The node broadcasts the next ballot.
1. Whenever the timer expires in following state, the node broadcasts B(`ACCEPT`, `NIL`) and goes to the next state.
1. Each node receives ballots and goes to the next state when,
   * the number of B(`ACCEPT`, `YES`) is greater than or equal to 2/3 of validators.
   * the number of B(`ACCEPT`, `NIL`) is greater than 1/3 of validators.
   * the number of B(`ACCEPT`, `NO`) and B(`ACCEPT`, `NIL`) is greater than 1/3 of validators.
1. It goes to the next state.

### `ALL-CONFIRM`
1. If the number of
   * B(`ALL-COMFIRM`, `YES`) is greater than 2/3 of validators,
      * The node confirms and saves the block with proposed transactions.
      * The node filters [invalid transactions](How-to-check-a-ballot-is-valid#transaction-validation) in the transaction pool.
   * B(`ALL-COMFIRM`, `NO`) and B(`ALL-COMFIRM`, `NIL`) is greater than 1/3 of validators,
      * The node confirms and saves the block with empty transactions
1. The node waits for TIMEOUT_GATHER_TRANSACTIONS to gather transactions for the next block.
1. It goes back to `INIT`

## Transaction Protocol
1. [`Transaction Protocol`](How-transactions-are-shared) is a protocol for sharing transactions between the nodes.