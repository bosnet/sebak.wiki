## Background
The SEBAK system can issue additional coins by congress voting about the public financing and by inflation.
The coins can be issued in three ways depending on the cause. 
The first is the way in which the entire coin is issued at once, the second is issued for a certain period periodically for a certain block height, and the third is issued in accordance with the conditions described in the contract.
Currently, it does not support the way through the contract but supports the two previous methods of issuance. And coin issuances by various causes are simultaneously confirmed and issued.

## Solutions
To support various coin issuances, the result of a Congress voting has to be stored on blockchain in advance. (out of the scope of this issue)
 1. ACTIVATE-PF transaction signed by congress voting committee is sent with the hash value of the Congress voting result.
 2. The block included ACTIVATE-PF transaction is reached to a consensus with nodes.
 3. Issuance instance is created by the ACTIVATE-PF transaction with the hash of congress voting result.
 4. If the issuance condition is "at once", each node will issue the entire coins to the address which is specified by the PF recardian contract. (ISSUE transaction)
 5. If the issuance condition is "periodic", each node will register the checker for coin issuance.
 6. Every proposer has to check the checker for coin issuance and has to issue coins according to the condition.
 7. According to the conditions, if the issuance is completed, the checker for coin issuance is removed.
 8. Issuance instance is removed by the DEACTIVATE-PF transaction with the hash of the congress voting result.

