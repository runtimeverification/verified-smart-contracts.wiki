Massive evaluation
- [ ] crawl erc20 contracts
- [ ] run minimal spec

Comparison with other tools

Contracts to verify
- [ ] Casper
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
