Welcome to the zk-optimistic-rollup wiki!

## Mass deposit

Deposits are merged into a `MassDeposit` and get included in a block at once.

[see more](https://github.com/wilsonbeam/zk-optimistic-rollup/wiki/Merged-leaves-for-merkle-tree-roll-up-proof)

## How to prove the roll-up result of massive items?

It supports using multiple transactions to generate the proof of the result for a massive roll-up. For that it stores the intermediate result on chain and to guarantee the sequence of the total appended items, it merges all appending items into a single bytes32 value every time.

[see more](https://github.com/wilsonbeam/zk-optimistic-rollup/wiki/Merged-leaves-for-merkle-tree-roll-up-proof)

## Serialization

Coordinators submit the layer-2 block data to the layer-1 as a serialized bytes array to cut down the gas cost. 

[see more](https://github.com/wilsonbeam/zk-optimistic-rollup/wiki/Serialization)