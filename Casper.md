# Contract Discussion
1. Inconsistent between `target_hash` and `target_epoch`

https://github.com/ethereum/casper/issues/57

2. `validator_index` or validators' signature checkers maybe different on different chains

It is OK because a validator has to wait two dynasties (two finalized blocks) to join a validator set, then the case in which he has two different identities for the same ether deposit would mean that there were two different finalized blocks (competing forks) and some previous validators were slashed. In such a case, the community is expected to either choose a chain to rally behind or simply both chains continue to exist (like eth/eth-classic) in which the people not at fault continue to have funds on both.

3. Bug caused by Vyper implicit conversion

https://github.com/ethereum/casper/issues/67

# Vyper compiler Discussion
1. Support for integer division

https://github.com/ethereum/vyper/issues/716

2. Improvement in `shift` function.

`shift` is compiled to the following code:
   ```
      ['if', ['sle', '_s', 0], 
             ['div', '_v', ['exp', 2, ['sub', 0, '_s']]], 
             ['mul', '_v', ['exp', 2, '_s']]]]],
   ```
   When `_s == 0`, `['div', '_v', ['exp', 2, ['sub', 0, '_s']]]` and `['mul', '_v', ['exp', 2, '_s']]]]` are the same. But in the `div` branch, it need to execute `sub` which potentially costs more gas. Suggest using `slt` instead of `sle`. On the other hand, [EIP145](https://github.com/ethereum/EIPs/blob/f6a0ec6c37b878b8f063b54a44c60013007f5b99/EIPS/eip-145.md) proposes supporting shift opcode directly in EVM. Not sure when it will happen.

# Protocol Discussion

1. accountable safety can be violated after many epochs without finalization (the "split network" case)

# To Do
1. Checking no reentrance exploit .