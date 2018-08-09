# Background

A node must check the validity of the ballot with transactions from proposer(Please refer to [How the consensus protocol works](How-the-consensus-protocol-works)). This is because only valid ballot must be agreed and confirmed.

## Ballot Structure

When a ballot is made by the proposer, it has `transactions` and `valid transactions`. The `valid transactions` set is a subset of `transactions`.

### Received Ballot Validation

A ballot is valid if all transactions in `valid transactions` set are passed the validation check by itself.

### Transaction Validation

A transaction is valid if,
1. it has unknown checkpoint,
1. the account has enough balance to pay for the transaction and
1. there is no target account.