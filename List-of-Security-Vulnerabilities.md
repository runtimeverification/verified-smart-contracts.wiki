
## Table of Contents

1.  [Integer Arithmetic](#org1f185e0)
2.  [Floating Point Arithmetic](#org70ac584)
3.  [Reentrancy](#orgf9d54a1)
4.  [Access Control](#org6d55064)
    1.  [Default Visibility](#orgcffc42f)
    2.  [Authentication With tx.origin](#org4fa2402)
    3.  [Signature Verification](#org1da8f97)
    4.  [Unprotected Functions](#org79b903b)
5.  [Code Injection via delegatecall](#org31d572b)
6.  [Signature Replay Attacks](#org9476f25)
7.  [Unchecked External Calls](#org79dacdb)
    1.  [Insufficient Gas Attacks](#orgfd8a738)
8.  [DOS](#org98ab01c)
    1.  [Unexpected Revert](#org774da42)
    2.  [Block Gas Limit](#org6e0b7cd)
    3.  [External Calls without Gas Stipends](#orgcd1de0d)
    4.  [Offline Owner](#org913efb1)
9.  [Entropy Illusion](#org52e4590)
10. [Privacy Illusion](#org740a808)
11. [Miner Attacks](#org4bcb8a6)
    1.  [Transaction Ordering](#orgf4807b1)
    2.  [Timestamp Manipulation](#orgc7639d9)
12. [Unexpected Ether](#orgaf213d5)
13. [External Contract Referencing](#orgc876f43)
14. [Uninitialized Storage Pointers](#orgfaaa9d9)
15. [Writes to Arbitrary Storage Locations](#org206eb61)
16. [Incorrect Interface](#org9c18b09)
17. [Arbitrary Jumps with Function Variables](#org31de46d)
18. [Variable Shadowing](#orgbdef312)
19. [Assert Violation](#org47d65a2)
20. [Dirty Higher Order Bits](#org308b871)
21. [Complex Modifiers](#org65a1628)
22. [Outdated Compiler](#org150ac0a)
23. [Use of Deprecated Solidity Functions](#org0fe4469)
24. [Function Selector Abuse](#function-selector-abuse)
25. [Experimental Language Features](#org0e436d6)
26. [Frontend (Off Chain) Attacks](#org3d4d9c2)
    1.  [Short Address Attack](#orge2bc80a)
27. [Historic Attacks](#org94754ed)
    1.  [Constructor Names](#orgfae98d5)
    2.  [Call Depth Attack](#org7700972)
    3.  [Constantinople Reentrancy](#org1cdbac3)
    4.  [Solidity Abi Encoder v2 Bug](#orgc992c1b)
28. Payable Multcall
29. [References](#orgdf00b55)

This page contains a comprehensive list of common smart contract security vulnerabilities, compiled from various sources. We use it as our reference list for security audits. In this page we only include basic information. Follow the links given in each section for more information.


<a id="org1f185e0"></a>

## Integer Arithmetic

Neither the EVM nor Solidity (before v0.8) provide builtin error reporting for arithmetic overflow/underflow. Consequently, applications need to check for these cases themselves. Furthermore, one cannot make the (seemingly reasonable) assumption that `x != -x`, because of [this case](https://gist.github.com/endorphin/b9d78601930922aea12ed3ce6a286576).

Note that since Solidity version 0.8, arithmetic operations revert on overflow and underflow. The developer can choose to bypass these checks by using the `unchecked` keyword, for example with `unchecked { x = a + b; }`

-   [Consensys Best Practices: Integer Overflow and Underflow](https://consensys.github.io/smart-contract-best-practices/known_attacks/#integer-overflow-and-underflow)
-   [DASP: Arithmetic Issues](https://www.dasp.co/#item-3)
-   [Sigmaprime: Arithmetic Over/Under Flows](https://blog.sigmaprime.io/solidity-security.html#ouflow)
-   [Solidity Documentation: Two's Complement / Underflows / Overflows](https://solidity.readthedocs.io/en/latest/security-considerations.html#two-s-complement-underflows-overflows)
-   [Solidity Documentation: Checked or Unchecked Arithmetic](https://docs.soliditylang.org/en/v0.8.9/control-structures.html?highlight=unchecked#checked-or-unchecked-arithmetic)
-   [SWC Registry: Integer Overflow and Underflow](https://smartcontractsecurity.github.io/swc-registry/docs/swc-101)
-   [Trail of Bits: Integer Overflow](https://github.com/crytic/not-so-smart-contracts/tree/master/integer_overflow)


<a id="org70ac584"></a>

## Floating Point Arithmetic

Fixed point numbers are not yet fully supported by solidity. User implementations may contain errors.

-   [Sigmaprime: Floating Points and Precision](https://blog.sigmaprime.io/solidity-security.html#precision)


<a id="orgf9d54a1"></a>

## Reentrancy

When a contract calls an external function, that external function may itself call the calling function. This can have unexpected effects. To prevent this sort of attack, a contract can implement a lock in storage that prevents re-entrant calls.

-   [Consensys Best Practices: Reentrancy](https://consensys.github.io/smart-contract-best-practices/known_attacks/#reentrancy)
-   [DASP: Reentrancy](https://www.dasp.co/#item-1)
-   [Sigmaprime: Reentrancy](https://blog.sigmaprime.io/solidity-security.html#reentrancy)
-   [Solidity Documentation: Reentrancy](https://solidity.readthedocs.io/en/latest/security-considerations.html#re-entrancy)
-   [SWC Registry: Reentrancy](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-107)
-   [Trail of Bits: Reentrancy](https://github.com/crytic/not-so-smart-contracts/tree/master/reentrancy)


<a id="org6d55064"></a>

## Access Control

There are a number of common mistakes relating to access control.

-   [DASP: Access Control](https://www.dasp.co/#item-2)


<a id="orgcffc42f"></a>

#### Default Visibility

The default visibility for Solidity functions is `public`. Developers may forget to specify the visibility for a function that is intended to be private, leading to possible vulnerabilities.

-   [SWC Registry: State Variable Default Visibility](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-108)
-   [SWC Registry: Function Default Visibility](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-100)
-   [Sigmaprime: Default Visibilities](https://blog.sigmaprime.io/solidity-security.html#visibility)


<a id="org4fa2402"></a>

#### Authentication With tx.origin

Solidity has a global variable, `tx.origin`, which returns the address of the account that originally sent the call. Using this variable for authentication leaves the contract vulnerable to a phishing-like attack.

-   [Sigmaprime: tx.origin Authentication](https://blog.sigmaprime.io/solidity-security.html#tx-origin)
-   [SWC Registry: Authentication Through tx.origin](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-115)
-   [Solidity Documentation: tx.origin](https://solidity.readthedocs.io/en/latest/security-considerations.html#tx-origin)


<a id="org1da8f97"></a>

#### Signature Verification

If a smart contract system implements its own signature verification scheme, it may contain vulnerabilities.

-   [SWC Registry: Lack of Proper Signature Verification](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-122)


<a id="org79b903b"></a>

#### Unprotected Functions

Contracts may implement other (more complex) forms of access control themselves. Errors in this code can lead to functions that should be private being accessible by an attacker. In particular, one should always check that any `selfdestruct` calls and ether withdrawals can only be made by those who are intented to be able to.

-   [SWC Registry: Unprotected SELFDESTRUCT](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-106)
-   [SWC Registry: Unprotected Ether Withdrawal](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-105)
-   [Trail of Bits: Unprotected Functions](https://github.com/crytic/not-so-smart-contracts/tree/master/unprotected_function)


<a id="org31d572b"></a>

## Code Injection via delegatecall

Solidity allows calling external contracts via the `DELEGATECALL` opcode, which executes the code of an external contract in the persistent context of the present contract. Certain contracts perform `DELEGATECALL` calls using user-provided call data, which can effectively give full control to an attacker.

-   [Sigmaprime: delegatecall](https://blog.sigmaprime.io/solidity-security.html#delegatecall)
-   [SWC Registry: delegatecall to Untrusted Callee](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-112)


<a id="org9476f25"></a>

## Signature Replay Attacks

If a smart contract system performs any sort of signature verification, it may be vulnerable to signature replay attacks. (Keep in mind that any signature sent to a contract via calldata will be publicly available.) Keeping track of processed signatures in storage is a simple way to prevent such attacks. Furthermore, in some cases, signatures may be malleable, i.e. an attacker may be able to modify them (so that they may be replayed) without destroying their validity.

-   [SWC Registry: Missing Protection Against Signature Replay Attacks](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-121)
-   [SWC Registry: Signature Malleability](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-117)


<a id="org79dacdb"></a>

## Unchecked External Calls

In Solidity, there are multiple ways to call an external contract and send ether. The function `transfer` reverts if the transfer fails. However, the functions `call` and `send` return false. Programmers may mistakenly expect `call` and `send` to revert, and fail to check for their return value.

-   [DASP: Unchecked Low Level Calls](https://www.dasp.co/#item-4)
-   [Sigmaprime: Unchecked CALL Return Values](https://blog.sigmaprime.io/solidity-security.html#unchecked-calls)
-   [Trail of Bits: Unchecked External Calls](https://github.com/crytic/not-so-smart-contracts/tree/master/unchecked_external_call)
-   [SWC Registry: Unchecked Call Return Value](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-104)


<a id="orgfd8a738"></a>

#### Insufficient Gas Attacks

If a function makes a call to an external subroutine with `call`, an attacker may be able to cause the function to only partially execute by sending a (precise) insufficient amount of gas.

-   [Consensys Best Practices: Insufficient Gas Griefing](https://consensys.github.io/smart-contract-best-practices/known_attacks/#insufficient-gas-griefing)


<a id="org98ab01c"></a>

## DOS

This is a broad category of attacks where an attacker may render a contract inoperable, temporarily or permanently.

-   [DASP: Denial of Service](https://www.dasp.co/#item-5)
-   [Sigmaprime: Denial of Service](https://blog.sigmaprime.io/solidity-security.html#dos)
-   [Trail of Bits: Denial of Service](https://github.com/crytic/not-so-smart-contracts/tree/master/denial_of_service)


<a id="org774da42"></a>

#### Unexpected Revert

An attacker may be able to exploit the fact that `transfer` (alternatively `require(addr.send(amount))`) reverts on failure to prevent a function from ever completing execution.

-   [Consensys Best Practices: DOS with Unexpected Revert](https://consensys.github.io/smart-contract-best-practices/known_attacks/#dos-with-unexpected-revert)
-   [SWC Registry: DOS with Failed Call](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-113)


<a id="org6e0b7cd"></a>

#### Block Gas Limit

In cases where the users of a system can manipulate how much computation (gas) is necessary for the execution of some function, it may be possible to DOS the system by causing the required gas to exceed the block gas limit. This is often the case in systems that loop over an array or mapping that can be enlarged by users at little cost.

-   [Consensys Best Practices: DOS with Block Gas Limit](https://consensys.github.io/smart-contract-best-practices/known_attacks/#dos-with-block-gas-limit)
-   [SWC Registry: DOS with Block Gas Limit](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-128)
-   [Solidity Documentation: Gas Limit and Loops](https://solidity.readthedocs.io/en/latest/security-considerations.html#gas-limit-and-loops)


<a id="orgcd1de0d"></a>

#### External Calls without Gas Stipends

In some cases, developers may want to make a transfer and continue execution regardless of the result. One way to achieve this is with `call.value(v)()`, however this may allow the recipient to consume all the gas of the calling function, preventing execution from continuing. See example 1 here:

-   [Sigmaprime: Denial of Service](https://blog.sigmaprime.io/solidity-security.html#dos)


<a id="org913efb1"></a>

#### Offline Owner

Some systems may become inoperable if the owner or some other authority goes offline / loses their private key. This should be avoided.


<a id="org52e4590"></a>

## Entropy Illusion

The EVM does not have support for uncertainty/random number generation. Contracts may try to simulate uncertainty in a way that is in fact predictable and exploitable. 

-   [DASP: Bad Randomness](https://www.dasp.co/#item-6)
-   [Sigmaprime: Entropy Illusion](https://blog.sigmaprime.io/solidity-security.html#entropy)
-   [Trail of Bits: Bad Randomness](https://github.com/crytic/not-so-smart-contracts/tree/master/bad_randomness)
-   [SWC Registry: Weak Sources of Randomness from Chain Attributes](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-120)
-   [Solidity Documentation: Private Information and Randomness](https://solidity.readthedocs.io/en/latest/security-considerations.html#private-information-and-randomness)


<a id="org740a808"></a>

## Privacy Illusion

Developers may forget that everything on chain is public, and store private data in the open.


<a id="org4bcb8a6"></a>

## Miner Attacks


<a id="orgf4807b1"></a>

#### Transaction Ordering

Miners can see transactions for a short time before they get included in a block, and exploit this information. They can also alter the order of transactions within a block. Users also have some influence over this process by setting gas prices. This can often pose a security risk, especially in systems where users are bidding or otherwise competing for something.

-   [DASP: Front-Running](https://www.dasp.co/#item-7)
-   [Sigmaprime: Race Conditions / Front-Running](https://blog.sigmaprime.io/solidity-security.html#race-conditions)
-   [Consensys Best Practices: Front-Running](https://consensys.github.io/smart-contract-best-practices/known_attacks/#front-running-aka-transaction-ordering-dependence)
-   [Trail of Bits: Race Conditions](https://github.com/crytic/not-so-smart-contracts/tree/master/race_condition)
-   [SWC Registry: Transaction Order Dependence](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-114)


<a id="orgc7639d9"></a>

#### Timestamp Manipulation

Many contracts use block timestamps for various purposes. Keep in mind that miners can slightly adjust them to their advantage.

-   [DASP: Time Manipulation](https://www.dasp.co/#item-8)
-   [Sigmaprime: Block Timestamp Manipulation](https://blog.sigmaprime.io/solidity-security.html#block-timestamp)
-   [Consensys Best Practices: Timestamp Dependence](https://consensys.github.io/smart-contract-best-practices/known_attacks/#timestamp-dependence)
-   [SWC Registry: Timestamp Dependence](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-116)


<a id="orgaf213d5"></a>

## Unexpected Ether

Certain contracts behave erroneously when their account contains ether. It is always possible to forcibly send ether to a contract (without triggering its fallback function), using `selfdestruct`, or by mining to the account.

-   [Sigmaprime: Unexpected Ether](https://blog.sigmaprime.io/solidity-security.html#ether)
-   [Consensys Best Practices: Forcibly Sending Ether](https://consensys.github.io/smart-contract-best-practices/known_attacks/#forcibly-sending-ether-to-a-contract)
-   [Trail of Bits: Forced Ether Reception](https://github.com/crytic/not-so-smart-contracts/tree/master/forced_ether_reception)
-   [Solidity Documentation: Sending and Receiving Ether](https://solidity.readthedocs.io/en/latest/security-considerations.html#sending-and-receiving-ether)


<a id="orgc876f43"></a>

## External Contract Referencing

When a contract delegates some of its functionality to an external contract whose address is either inaccessible or subject to change, a benign implementation may be swapped out for a malicious one.

-   [Sigmaprime: External Contract Referencing](https://blog.sigmaprime.io/solidity-security.html#contract-reference)


<a id="orgfaaa9d9"></a>

## Uninitialized Storage Pointers

Local variables in solidity functions default to `storage` or `memory` depending on their type. Uninitialized local storage variables can point to unexpected storage locations in the contract, leading to intentional or unintentional vulnerabilities. 

-   [Sigmaprime: Uninitialized Storage Pointers](https://blog.sigmaprime.io/solidity-security.html#storage)
-   [SWC Registry: Uninitialized Storage Pointer](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-109)


<a id="org206eb61"></a>

## Writes to Arbitrary Storage Locations

In general, writes to arbitrary storage locations should be avoided. This can occur, for example, if a storage array is written to at an index specified by a user.

-   [SWC Registry: Write to Arbitrary Storage Location](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-124)


<a id="org9c18b09"></a>

## Incorrect Interface

Typos or mistakes in the type signature of a function can lead to the fallback function being called instead.

-   [Trail of Bits: Incorrect Interfaces](https://github.com/crytic/not-so-smart-contracts/tree/master/incorrect_interface)


<a id="org31de46d"></a>

## Arbitrary Jumps with Function Variables

If a contract uses function variables, an attacker may be able to manipulate a function variable to point to an unexpected location.

-   [SWC Registry: Arbitrary Jump with Function Type Variable](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-127)


<a id="orgbdef312"></a>

## Variable Shadowing

If multiple variables with the same name are declared in different scopes, there may be unintended effects. This is easy to miss in the case where a contract inherits from a contract implemented in a separate file.

-   [Trail of Bits: Variable Shadowing](https://github.com/crytic/not-so-smart-contracts/tree/master/variable%20shadowing)
-   [SWC Registry: Incorrect Inheritance Order](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-125)
-   [SWC Registry: Shadowing State Variables](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-119)


<a id="org47d65a2"></a>

## Assert Violation

Properly functioning code should never violate an `assert` statement. This can occur if developers mistakenly use `assert` instead of `require`.

-   [SWC Registry: Assert Violation](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-110)
-   [SWC Registry: Requirement Violation](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-123)
-   [Solidity Documentation: Error Handling](https://solidity.readthedocs.io/en/latest/control-structures.html?highlight=assert#error-handling-assert-require-revert-and-exceptions)


<a id="org308b871"></a>

## Dirty Higher Order Bits

If `keccak256(msg.data)` or some similar hash functionality is used (for example to log past calls), be aware that functions of types that don't occupy 32 bytes may be called with identical arguments but different hashes.

-   [Solidity Documentation: Minor Details](https://solidity.readthedocs.io/en/latest/security-considerations.html#minor-details)


<a id="org65a1628"></a>

## Complex Modifiers

Use modifiers only for input validation with `require`. Modifiers should not contain any substantive logic, because that logic will be executed before any input validation done at the start of function bodies.

-   [Consensys Best Practices: Use Modifiers Only for Assertions](https://consensys.github.io/smart-contract-best-practices/recommendations/#use-modifiers-only-for-assertions)


<a id="org150ac0a"></a>

## Outdated Compiler

Never use a compiler version that is significantly out of date. Implementations should specify an exact compiler version with `pragma`.

-   [SWC Registry: Outdated Compiler](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-102)
-   [SWC Registry: Floating Pragma](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-103)


<a id="org0fe4469"></a>

## Use of Deprecated Solidity Functions

Avoid the use of deprecated solidity functions.

-   [SWC Registry: Use of Deprecated Solidity Functions](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-111)

<a id="function-selector-abuse"></a>

## Function Selector Abuse

To call a function on another contract, the standard ABI way to do so is to pass as calldata a function "selector", followed by the encoded arguments. You can read more [here](https://docs.soliditylang.org/en/v0.8.7/abi-spec.html), but a short example follows.

In solidity, a call may look like `otherContract.foo("hello")`, but in reality, the call becomes `address(otherContract).call(abi.encodeWithSignature("foo(string)", "hello"))` which in practice becomes
```
0xf31a69690000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000568656c6c6f000000000000000000000000000000000000000000000000000000
```

The first 4 bytes `0xf31a6969`, are called the function selector, and consist of the first 4 bytes of the Keccak256 hash of the string "foo(string)". All ABI-compliant contracts on Ethereum begin by looking at these bytes of the calldata and jump to the corresponding function body.

If a contract performs a call to an external contract, and the user can influence *any* part of the method signature (such as the function name, or its type), they can call *any* function on the external contract, simply by manipulating the string until a selector matching the desired one is found.

This was behind the Poly Network hack in August 2021, where an attacker crafted messages on one chain which got processed on another chain. The contracts assumed well-behaved transactions, and the attacker managed to trick the contracts into calling privileged functions on yet other contracts. https://twitter.com/kelvinfichter/status/1425217056660721666

<a id="org0e436d6"></a>

## Experimental Language Features

Avoid experimental language features, as these are not properly tested and have contained [vulnerabilities](https://blog.ethereum.org/2019/03/26/solidity-optimizer-and-abiencoderv2-bug/) in the past.


<a id="org3d4d9c2"></a>

## Constructor call

## Frontend (Off Chain) Attacks

These are possible vulnerabilities in frontends to ethereum contracts, not vulnerabilities in the contracts themselves. (Possibly out of scope.)


<a id="orge2bc80a"></a>

#### Short Address Attack

Frontends should validate any input used to make transactions on chain.

-   [Sigmaprime: Short Address / Parameter Attack](https://blog.sigmaprime.io/solidity-security.html#short-address)
-   [DASP: Short Address Attack](https://www.dasp.co/#item-9)


<a id="org94754ed"></a>

## Historic Attacks


<a id="orgfae98d5"></a>

#### Constructor Names

Fixed in solidity `v0.4.22`

-   [Sigmaprime: Constructors with Care](https://blog.sigmaprime.io/solidity-security.html#constructors)
-   [Trail of Bits: Wrong Constructor Name](https://github.com/crytic/not-so-smart-contracts/tree/master/wrong_constructor_name)
-   [SWC Registry: Incorrect Constructor Name](https://smartcontractsecurity.github.io/SWC-registry/docs/SWC-118)


<a id="org7700972"></a>

#### Call Depth Attack

Fixed in [EIP 150](https://github.com/ethereum/EIPs/issues/150)

-   [Consensys Best Practices: Call Depth Attack](https://consensys.github.io/smart-contract-best-practices/known_attacks/#call-depth-attack-deprecated)
-   [Solidity Documentation: Callstack Depth](https://solidity.readthedocs.io/en/latest/security-considerations.html#callstack-depth)


<a id="org1cdbac3"></a>

#### Constantinople Reentrancy

-   [Consensys Best Practices: Constantinople Reentrancy Attack](https://consensys.github.io/smart-contract-best-practices/known_attacks/#constantinople-reentrancy-attack)


<a id="orgc992c1b"></a>

#### Solidity Abi Encoder v2 Bug

Fixed in solidity `v0.5.7`

-   [Ethereum.org Blog](https://blog.ethereum.org/2019/03/26/solidity-optimizer-and-abiencoderv2-bug/)

## Payable Multicall

This is present when Multicall is used on any contract which reads the value of `msg.value`.
Multicall is a pattern to call several contract endpoints in one transaction, using `delegatecall`.
A contract endpoint may implicitly assume that it is called in a single transaction, by looking at `msg.value`.
Since the value is defined per transaction, calling the same endpoint twice in one multicall means that the same `msg.value` may be read several times, even though the value was only transferred once.

For example, if a token contract accepts ETH in exchange for tokens in a `swap` function, and the contract implements multicall, an attacker may call swap several times in one transaction.
Let's say the attacker sends along 1 ETH in the multicall transaction, which would normally give them 100 tokens.
Each call to the `swap` function will read `msg.value` and transfer 100 tokens to the attacker.
If the attacker calls `swap` 10 times in one multicall, they will get 1,000 tokens in exchange for 1 ETH.

-   [Uniswap v3 issue](https://github.com/Uniswap/v3-periphery/issues/52)

<a id="orgdf00b55"></a>

## References

-   [DASP Top 10](https://www.dasp.co/)
-   [Sigmaprime Solidity Security](https://blog.sigmaprime.io/solidity-security.html)
-   [Consensys Best Practices](https://consensys.github.io/smart-contract-best-practices/known_attacks/)
-   [Trail of Bits "Not So Smart Contracts"](https://github.com/trailofbits/not-so-smart-contracts)
-   [SWC Registry](https://smartcontractsecurity.github.io/SWC-registry/)
-   [Solidity Documentation: Security Considerations](https://solidity.readthedocs.io/en/latest/security-considerations.html)
-   [Ethereum Wiki: Safety](https://github.com/ethereum/wiki/wiki/Safety)
-   [Trail of Bits Reference List](https://github.com/crytic/awesome-ethereum-security)

