# Consensus Protocol

There are two protocols for consensus. One is `ISAAC` and another is `Transaction Protocol`.

## `ISAAC`
The `ISAAC` is a consensus protocol based on BFT. 

### `INIT`
Proposed or received a block.

### `SIGN`
Checked that the proposed block is valid by itself

### `ACCEPT`
Checked that the proposed block is valid by validators

### `ALL-CONFIRM`
Confirmed the proposed block

## Voting Process

### `INIT` → `SIGN`
1. [The proposer](How-to-select-the-proposer) of this round broadcast a ballot with a block and voting state is `INIT`
1. The other nodes wait for the block
1. A little bit later, whole nodes have the proposed block
1. Each node checks [the block is valid](How-to-check-the-block-is-valid).
1. If it is valid, the node broadcasts a ballot with `SIGN` state
1. When the `INIT` time is over, the round number is increased and the process goes back to start the voting process

### `SIGN` → `ACCEPT`
1. Each node receives ballots.
1. When the number of `SIGN` ballots is bigger than +2/3 of validators, voting state transitions `SIGN` to `ACCEPT`
1. When the `SIGN` time is over, the round number is increased and the process goes back to start the voting process.

### `ACCEPT` → `ALL-CONFIRM`
1. Each node checks [the block is valid](How-to-check-the-block-is-valid).
1. If it is valid, the node broadcasts a ballot with `ACCEPT` state
1. Each node receives ballots.
1. When the number of `ACCEPT` ballots is bigger than +2/3 of validators, voting state transitions `ACCEPT` to `ALL-CONFIRM`
1. When the `ACCEPT` time is over, the round number is increased and the process goes back to start the voting process.

### `ALL-CONFIRM` → `INIT`
1. In `ALL-CONFIRM` state, 
1. Each node saves the proposed block.
1. The height is increased.
2. Go back to start the voting process(`INIT`).

## Transaction Protocol
1. Transactions are shared in `Transaction Protocol`[How-to-transactoins-shared]
