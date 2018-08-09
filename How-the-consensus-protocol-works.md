# Consensus Protocol

There are two protocols for consensus. One is `ISAAC` protocol and another is `Transaction Protocol`.

## `ISAAC` Protocol
The `ISAAC` is a consensus protocol based on BFT.

## Voting States
1. `INIT` - Proposed or received a block.

1. `SIGN` - Checked that the proposed block is valid by itself

1. `ACCEPT` - Checked that the proposed block is valid by validators

1. `ALL-CONFIRM` - Confirmed the proposed block

## Voting Process

### `INIT` → `SIGN`
1. [The proposer](How-to-select-the-proposer) of this round broadcasts a ballot with a block and voting state is `INIT`
1. The other nodes wait for the block.
1. A little bit later, whole nodes have the proposed block.
1. Each node checks [the block is valid](How-to-check-the-block-is-valid).
   * If the block is valid, the node broadcasts a ballot with `SIGN` state and `Yes` voting hole.
   * If the block is invalid, the node broadcasts a ballot with `SIGN` state and `No` voting hole.
1. When the `INIT` time is over, the round number is increased and the voting process restarts.

### `SIGN` → `ACCEPT`
1. Each node receives ballots.
   * When the number of `SIGN` ballots with `Yes` voting hole is bigger than +2/3 of validators, voting state transitions `SIGN` to `ACCEPT` and voting hole is `Yes`.
   * When the number of `SIGN` ballots with `No` voting hole is bigger than +1/3 of validators, voting state transitions `SIGN` to `ACCEPT` and voting hole is `No`.
1. The node broadcasts a ballot with the voting state and the voting hole.
1. When the `SIGN` time is over, the round number is increased and the voting process restarts.

### `ACCEPT` → `ALL-CONFIRM`
1. Each node receives ballots.
   * When the number of `ACCEPT` ballots with `Yes` voting hole is bigger than +2/3 of validators, voting state transitions `ACCEPT` to `ALL-CONFIRM`.
   * When the number of `ACCEPT` ballots with `No` voting hole is bigger than +1/3 of validators, the round number is increased and the voting process restarts.
1. When the `ACCEPT` time is over, the round number is increased and the voting process restarts.

### `ALL-CONFIRM` → `INIT`
1. Each node saves the proposed block.
1. The height is increased and the voting process restarts.

## Transaction Protocol
1. [`Transaction Protocol`](How-to-transactions-shared) is a protocol for sharing transactions between the nodes.
