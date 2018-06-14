## States

There are 4 state, `INIT` → `SIGN` → `ACCEPT` → `ALL-CONFIRM`


## State Transition

* If same source address is found in boxes, it will be ignored.; except 'reserved box'. if found in 'reserved box', reserved one will be removed.
* If same target address is found in boxes after `INIT`, it will wait until previous one is finished.

### `INIT` → `SIGN`

This state, trying to broadcast new incoming transaction from client to the entire network.

* The new incoming transaction(`Txm`) from client will be assigned `INIT` state.

* broadcast the ballot(`Ba`), which generated from`Txm` to the validators of current node
    * Each node receives `Ba` and make their own `Ba` and then, broadcast it

* Each validator will wait `Ba`, to check 100% threshold to receive from all the **connected** validators.
    * If passed,
        - `Ba` will be added to 'voting box' and removed from 'waiting box'


### `SIGN` → `ACCEPT`

This state, each node tries to validate `Ba` and it's `Txm` and update `Ba` with voting result(we call it 'voting hole'). If `Ba` in `SIGN`, it means that the `Txm` of `Ba` is fully broadcasted to the whole network.

* The validation result, 'voting hole' will be set in ballot
* broadcasting `Ba` and * check threshold. Not like `INIT`, the the threshold of `SIGN` should not be 100%. 100% threshold of `INIT` can spread a transaction to entire network.

### `ACCEPT` → `ALL-CONFIRM`

This state, check all the network have reached to `ACCEPT` and ready to store it in block.

* broadcast `Ba` and check threshold

### `ALL-CONFIRM`

This state, confirmed `Ba` and its `Txm` will be stored in block and the consensus process will be ended.
