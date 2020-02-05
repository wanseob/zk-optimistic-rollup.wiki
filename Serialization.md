Where's the code?
[Types.sol](https://github.com/wilsonbeam/zk-optimistic-rollup/blob/59501511676c7494a2e5901c1549d63140ea0094/contracts/libraries/Types.sol#L165)

## Block data
- Header(first 564 bytes)
- Body(variable)

## Header
```
[32] parentBlock;
/** UTXO roll up  */
[32] prevUTXORoot;
[32] prevUTXOIndex;
[32] nextUTXORoot;
[32] nextUTXOIndex;
/** Nullifier roll up  */
[32] prevNullifierRoot;
[32] nextNullifierRoot;
/** Withdrawal roll up  */
[32] prevWithdrawalRoot;
[32] prevWithdrawalIndex;
[32] nextWithdrawalRoot;
[32] nextWithdrawalIndex;
/** Transactions */
[32] depositRoot;
[32] transferRoot;
[32] withdrawalRoot;
[32] migrationRoot;
/** Etc */
[32] fee;
[32] metadata;
[32] proposer;
```
Total 564 bytes

## Body

### MassDeposits
```
[1] Number of MassDeposits
[32 * Number of MassDeposits] MassDepositIds
```
### Transfers
```
[2] Number of transfer txs
transfers.forEach(transfer => 
    [1] number of inputs
    [1] number of outputs
    [32] fee
    [32 * number of inputs] inclusion references
    [32 * number of inputs] nullifiers
    [32 * number of outputs] outputs
    [256] snarks
)
```
Standard transfer using 2 by 2 is 482 bytes

### Withdrawals
```
[2] Number of withdrawal txs
transfers.forEach(transfer => 
    [32] amount
    [32] fee
    [20] recipient
    [1] number of inputs
    [32 * number of inputs] inclusion references
    [32 * number of inputs] nullifiers
    [256] snarks
)
```
Standard withdwal using 2 inputs is 469 bytes

### Migrations
```
[2] Number of migration txs
transfers.forEach(transfer => 
    [32] newleaf
    [20] destination
    [32] amount
    [32] fee
    [32] migrationFee
    [1] number of inputs
    [32 * number of inputs] inclusion references
    [32 * number of inputs] nullifiers
    [256] snarks
)
```
Standard migration using 2 inputs is 533 bytes

## Total block data size
if there're
- 1 MassDeposit
- 100 Transfers
- 10 Withdrawals
- 10 Migrations

= 58259 bytes = 932144 gas ~= 7767 calldata gas / tx