## Hammad751
# Project Findings
> This Project is very risky becuase of multiple issues, mainly old dependencies, unsafe contract, no tests, missing setup instructions and wrong project structure.

> Also this project is not a blockchain dapp, it is a blog with blockchain features.

> I tried to find the issues and suggest a solution as well in each category in this very limited time.

> Im available for a quick call to discuss it further
## 1. Very Old Dependencies
*    The project uses software libraries that are 5 years old like React 16, Web3.js 0.14 and Truffle 3 mentioned in `package.json` (dependencies section).
*    Old software has security issues and lack of new features.
*    Now we need to upgrade all tools to their latest stable versions.

## 2. Unsafe Contract
*    The contract use Solidity 0.4.2, which is very old  unsafe version, mentioned in `contracts/Authentication.sol`
*    It could lead to stolen funds and it lacks modern safety checks. 
*    We need to rewrite contracts using Solidity 0.8.0 or newer version.

## 3. No Tests for the Backend Server
*    The backend server has no tests.
*    Changes might break the server without warning.
*    Also test command prints error in `server/package.json` 
*    We need to write comprehensive tests for all server functions.

## 4. Setup Instructions Missing
*    Instructions require downloading the entire Ethereum testnet using `geth`which is not good.
*    This setup is very slow process.
*    We need to use modern local chains like Hardhat or Anvil (foundry forge).

## 5. Wronge Project Structure
*    No integration between backend and frontend blockchain dapp. 
*    The Blockchain DApp is not connected to Blog backend.
*    It is unclear where data stores, which increasing complexity and maintenance costs.
*    Comparison of `server/routes/api` and `src/App.js`.
*    We need to make a fully decentralized or standard web app. But here we are mising both.
