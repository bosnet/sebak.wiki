The proposer is selected based on block height and round.

## Block Height

Last confirmed block height.

## Round

Round is a variable used within one block generation cycle.
When some nodes do not run normally, the round is needed to select a normal node for proposer.

## Select Proposer Function

1. Sorting validators by valiator address alphabetically.
1. Generating string of "{block height string} + '+' + {round number string}".
1. Changing the string to the hash(byte array).
1. Adding all bytes in the hash
1. Finding n'th validator