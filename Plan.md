Casper
- [ ] first meeting
- [ ] read articles & youtube videos
- [ ] read yoichi's proofs
- [ ] read viper code
- [ ] extract viper level spec

Large-scale evaluation
- [ ] talk to andrew
- [ ] run erc20 with minimal spec
- [ ] crawl erc20 contracts
- [ ] run minimal spec

Comparison with other tools
- [ ] zeus, ndss
- [ ] manticore, trail of bits
- [ ] oyente
- [ ] maian: arxiv 1802.06038
- [ ] securify

Solutions page
- [ ] comparison table

Vyper semantics
- [ ] release translation semantics with v1.0
- [ ] test translation semantics with conformance test suite
- [ ] standalone semantics

Contracts to verify
- [ ] ERC777
- [ ] DappSys
- [ ] MultiSig: two versions

Completeness
- [ ] function/transaction level specs
- [ ] negative cases, so that union of lhs = total
- [ ] external contract calls

Meta-level properties
- [ ] totalSupply == sum(balances)
- [ ] (limited) sequential consistency: ultimate way to prevent forerunning attacks
- [ ] no stuck funds: liveness