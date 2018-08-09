# Background

A node must check the validity of the proposed block at some point(Please refer to [How the consensus protocol works](How-the-consensus-protocol-works)). This is because only valid blocks must be agreed and confirmed. One example of an invalid block is the block which has double spending transactions. 

# Block Structure
```go
type Block struct {
        Header              Header
        Transactions        []string
        PrevConsensusResult  ConsensusResult
}
```

# How to Validate the Block

A block is valid if,
1. the header is valid,
1. all transactions are valid and
1. the prevConsensusResult is valid.

## Header Validation

It will be updated soon.

## Transaction Validation

### Format Validation

The transaction format is valid if,
1. the sender's public address is valid,
2. the format of checkpoint is valid,
3. the transaction fee is less than the agreed fee in the network and
4. all operations in the transaction are valid

### Content Validation
The transaction content is valid if,
1. the transaction has not been included in the whole blocks,
2. there are more than one transaction from one account and
3. the account does not have enough balance to pay for the transaction.

## Previous ConsensusResult Validation

It will be updated soon.