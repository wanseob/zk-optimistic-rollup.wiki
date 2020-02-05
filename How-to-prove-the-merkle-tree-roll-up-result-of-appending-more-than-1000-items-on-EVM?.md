## Mission

Proving the validity of the root transition of a custom hash function merkle tree on EVM

**Original merkle tree**
- Root: 0xabcd...
- Index: m

**Items to add**
- [leaf_1, leaf_2, ..., leaf_n]

**Updated merkle tree**
- Root: 0xfdec...
- Index: m + n

## Problem

1. If we use a custom hash function to construct a merkle tree, it usually becomes very expensive in the EVM. we need to hash TREE_DEPTH times and it becomes not possible to append a lot of items for example 1,000 at once. Therefore to add a massive number of items, we should split the transactions.

2. When we split transactions, in the end, we should prove that the given items are added sequentially.

## Solution

The solution is recording the intermediate result. For the intermediate result, we record the intermediate `mergedLeaves` together. Let's see how it works. 

For exampple, 
- `startRoot` is `0x0001234...`
- `startIndex` is 38
- `itemsToAdd` is `[0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09]`
- we are now trying to prove `resultRoot` is `0xabcd1234...` when after adding all items in the `itemsToAdd` list.

We're going to add 3 items at once, so after 2 times of transactions, we can have a proof for the merkle tree transition on EVM. Note that every hash calculation results are random value in this example.

1. Start
    ```
    startRoot = 0x0001234...;
    startIndex = 38;
    currentRoot = 0x0001234...;
    currentIndex = 38;
    mergedLeaves = 0x0
    ```
2. Add the first item
    ```
    startRoot = 0x0001234...;
    startIndex = 38;
    currentRoot = 0xAFCA1234...;
    currentIndex = 39;
    mergedLeaves = keccak256(0x0, 0x01) = 0xA0... 
    ```
3. Add the second item
    ```
    startRoot = 0x0001234...;
    startIndex = 38;
    currentRoot = 0xBA891234...;
    currentIndex = 40;
    mergedLeaves = keccak256(0xA0..., 0x02); = 0xB1...
    ```
4. Add the third item & record to the storage
    ```
    startRoot = 0x0001234...;
    startIndex = 38;
    currentRoot = 0xC9B31234...;
    currentIndex = 41;
    mergedLeaves = keccak256(0xB1..., 0x03); = 0xC3...
    ```
5. To add the fourth item, we will retrive the result from the storage and keep going to append items.
6. As a result we now have the result on Ethereum storage which proves the valid merkle tree transition by the EVM calculation.
    ```
    startRoot = 0x0001234...;
    startIndex = 38;
    currentRoot = 0xF1F3A4B...;
    currentIndex = 47;
    mergedLeaves = 0xDEFEDFED...;
    ```
    Using this stored result, we can validate the following information is valid or not. The validation only returns the validity when the result of merging all items in the`itemsToAdd` is same with the `mergedLeaves` of the stored proof result.
    ```
    startRoot: 0x0001234...,
    startIndex: 38,
    itemsToAdd: [0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09],
    resultRoot: 0xF1F3A4B,
    resultIndex: 47
    ```
    Here, we merge all items of the `itemsToAdd` with the following code.
    ```solidity
    merged = bytes32(0);
    for(uint i = 0; i < itemsToAdd.length; i++) {
        merged = keccak256(merged, itemsToAdd[i]);
    }
    ```

## Conclusion

1. Using this system, we can create a proof for the merkle tree roll up using multiple transactions.
2. It uses `keccak256` to check the exact sequence of the item appending.


[See the detail implementation](https://github.com/wilsonbeam/merkle-tree-rollup/blob/bc14f76f509c1d66e18686ad3f6bf3ed90b7f16f/contracts/library/OPRULib.sol#L40) 