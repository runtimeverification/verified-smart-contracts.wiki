# Truffle Framework for developing and executing Solidity unit tests

Using KEVM and kprove, you can write tests for EVM bytecode the same way you can write specifications, the only difference is that tests may contain mostly concrete variables. The bytecode will, obviously, run on the KEVM using the algorithm implemented by kprove. 

However, you may be interested in writing/running tests in an actual Ethereum development environment. 

If the code you're testing is Solidity code, one of the most popular development frameworks for Solidity applications is a Node.js-based framework called [Truffle](https://truffleframework.com/). It includes a testing framework with which you can write and run tests on a local development Ethereum blockchain such as [Ganache](https://truffleframework.com/ganache). The tests can be written either in JavaScript using [Mocha](https://mochajs.org/) and [Chai](https://www.chaijs.com/), or in Solidity. If you're curious about how the interaction between Node and Solidity contracts is achieved, you can check out the documentation on [contract abstraction](https://truffleframework.com/docs/truffle/getting-started/interacting-with-your-contracts).

# Installation and setup:
1. Install [Node.js](https://nodejs.org/en/) and [npm](https://www.npmjs.com/). If installing npm on Ubuntu 18.04, you might have user permissions issues, e.g. installing packages might require root privileges. Install [nvm](https://github.com/creationix/nvm) first and you shouldn't run into these issues.
2. Install Truffle: `npm install -g truffle`
3. Install [Ganache](https://truffleframework.com/ganache).
4. Create your own Solidity project or clone an existing project (which was developed using Truffle). First run Ganache and make sure that the port number Ganache uses is the one specified in `truffle-config.js` or in `truffle.js`. Use `truffle test` in the project's root directory to run all the tests. If compilation fails you might need to install additional dependencies, you can do this using `npm install <name-of-package>`. 
