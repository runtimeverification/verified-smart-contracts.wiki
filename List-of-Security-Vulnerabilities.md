# Introduction
This page contains a comprehensive list of common smart contract security vulnerabilities, compiled from various sources. We use it as our reference list for security audits. In this page we only include basic information. Please click the links in sub-titles to see more details for each attack.

# The list

## 1. [Re-Entrancy](https://blog.sigmaprime.io/solidity-security.html#reentrancy)
happens when a contract A calls a malicious external contract B as part of its operation, which recursively calls A again. Consequently, a transaction that would normally be allowed to run only once, can be executed multiple times. To prevent this sort of attack, contract A must modify its internal state before calling B, in such a way as to detect and prevent re-entrancy.

## 2. [Arithmetic Over/Under Flows](https://blog.sigmaprime.io/solidity-security.html#ouflow)


## 3. [Unexpected Ether](https://blog.sigmaprime.io/solidity-security.html#ether)

## 4. [Delegatecall](https://blog.sigmaprime.io/solidity-security.html#delegatecall)

## 5. [Default Visibilities](https://blog.sigmaprime.io/solidity-security.html#visibility)

## 6. [Entropy Illusion](https://blog.sigmaprime.io/solidity-security.html#entropy)

## 7. [External Contract Referencing](https://blog.sigmaprime.io/solidity-security.html#contract-reference)

## 8. [Short Address/Parameter Attack](https://blog.sigmaprime.io/solidity-security.html#short-address)

## 9. [Unchecked CALL Return Values](https://blog.sigmaprime.io/solidity-security.html#unchecked-calls)

## 10. [Race Conditions / Front Running](https://blog.sigmaprime.io/solidity-security.html#race-conditions)

## 11. [Denial Of Service (DOS)](https://blog.sigmaprime.io/solidity-security.html#dos)

## 12. [Block Timestamp Manipulation](https://blog.sigmaprime.io/solidity-security.html#block-timestamp)

## 13. [Constructors with Care](https://blog.sigmaprime.io/solidity-security.html#constructors)

## 14. [Unintialised Storage Pointers](https://blog.sigmaprime.io/solidity-security.html#storage)

## 15. [Floating Points and Numerical Precision](https://blog.sigmaprime.io/solidity-security.html#precision)

## 16. [tx.origin Authentication](https://blog.sigmaprime.io/solidity-security.html#tx-origin)

## 17. [Constantinople gas issue](https://blog.ethereum.org/2019/01/15/security-alert-ethereum-constantinople-postponement/)
