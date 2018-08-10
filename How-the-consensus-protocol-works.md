# Consensus Protocol

There are two protocols for consensus. One is `ISAAC` protocol and another is `Transaction Protocol`.

## `ISAAC` Protocol
The `ISAAC` is a consensus protocol based on `PBFT`.

## Voting States
1. `INIT` - Proposed or received a ballot with transactions.

1. `SIGN` - Checked that the ballot is valid by itself.

1. `ACCEPT` - Checked that the ballot is valid by validators.

1. `ALL-CONFIRM` - Confirmed block with the valid transactions in the ballot.

## Voting Process

### Start
* At the beginning of the network, the genesis block is saved with zero block height and zero round.
* If the node has previous block, it goes to the next step with previous block height and zero round.

### `INIT` → `SIGN`
1. The node sets a timer to 3 sec.
1. Whenever the timer expires in following step, the round number is increased and the voting process restarts from `INIT`.
1. Propose block step proceeds as follows.
   * [The proposer](How-to-select-the-proposer) of this round broadcasts a ballot.
       * A ballot includes valid transaction hashes with voting state `INIT`
   * The other nodes wait for the ballot.
   * A little bit later, all nodes have the proposed block.
1. Each node checks [the ballot is valid](How-to-check-a-ballot-is-valid).
   * If the ballot is valid, the node broadcasts a ballot with `SIGN` state and `Yes` voting hole.
   * If the ballot is invalid, the node broadcasts a ballot with `SIGN` state and `No` voting hole.
1. The timer is set to infinite and it goes to the next step.

### `SIGN` → `ACCEPT`
1. The node resets the timer to 3 sec.
1. Whenever the timer expires in following step, the round number is increased and the voting process restarts from `INIT`.
1. Each node receives ballots.
   * When the number of `SIGN` ballots with `Yes` voting hole is bigger than +2/3 of validators, voting state transitions `SIGN` to `ACCEPT` and voting hole is `Yes`.
   * When the number of `SIGN` ballots with `No` voting hole is bigger than +1/3 of validators, voting state transitions `SIGN` to `ACCEPT` and voting hole is `No`.
1. The node broadcasts a ballot with the voting state and the voting hole.
1. It goes to the next step.

### `ACCEPT` → `ALL-CONFIRM`
1. The node resets the timer to 3 sec.
1. Whenever the timer expires in following step, the round number is increased and the voting process restarts from `INIT`.
1. Each node receives ballots.
   * When the number of `ACCEPT` ballots with `Yes` voting hole is bigger than +2/3 of validators, voting state transitions `ACCEPT` to `ALL-CONFIRM`.
   * When the number of `ACCEPT` ballots with `No` voting hole is bigger than +1/3 of validators, the round number is increased and the voting process restarts.
1. It goes to the next step.

### `ALL-CONFIRM` → `INIT`
1. The node confirms and saves the proposed block.
1. The node filters [invalid transactions](How-to-check-a-ballot-is-valid#transaction-validation) in the transaction pool.
1. The block height is increased and the round number is initialized to zero.
1. It goes back to `INIT` → `SIGN`

## Transaction Protocol
1. [`Transaction Protocol`](How-transactions-are-shared) is a protocol for sharing transactions between the nodes.