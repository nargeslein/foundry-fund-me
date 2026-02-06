# FundMe - Decentralized Crowdfunding Contract

A smart contract built with Solidity that allows users to fund a project while ensuring minimum contributions based on real-time ETH/USD price feeds from Chainlink. The contract owner can withdraw all accumulated funds.

## Features

- **Minimum Funding Requirement**: Uses Chainlink price feeds to enforce a minimum contribution of $5 USD in ETH
- **Dynamic Pricing**: Converts ETH amounts to USD values using real-time price data
- **Owner-Only Withdrawals**: Only the contract owner can withdraw collected funds
- **Gas-Optimized Withdrawal**: Includes a `cheaperWithdraw()` function that optimizes gas usage by caching array data
- **Secure Architecture**: Implements custom errors and proper access control

## Project Structure

```
foundry-fund-me/
├── src/
│   ├── FundMe.sol           # Main crowdfunding contract
│   └── PriceConverter.sol    # Library for ETH/USD price conversion
├── script/
│   ├── DeployFundMe.s.sol   # Deployment script
│   └── HelperConfig.s.sol    # Network configuration helper
├── test/
│   ├── FundMeTest.t.sol     # Unit and integration tests
│   └── mocks/
│       └── MockV3Aggregator.sol  # Mock price feed for testing
├── lib/
│   ├── chainlink-brownie-contracts/  # Chainlink interface library
│   └── forge-std/                     # Foundry standard library
└── foundry.toml             # Foundry configuration
```

## Smart Contracts

### FundMe.sol
Main contract that handles:
- **fund()**: Allows users to contribute ETH (minimum $5 USD)
- **withdraw()**: Owner can withdraw all funds (resets all funders)
- **cheaperWithdraw()**: Optimized version using memory arrays to reduce gas costs
- **Getter functions**: Access to funders list and funding amounts

### PriceConverter.sol
Library providing:
- **getPrice()**: Fetches current ETH/USD price from Chainlink aggregator
- **getConversionRate()**: Converts ETH amounts to USD equivalent

## Getting Started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- Git

### Installation

```bash
git clone <repository-url>
cd foundry-fund-me
forge install
```

### Build

```bash
forge build
```

### Test

```bash
forge test
```

View test coverage:
```bash
forge coverage
```

### Deploy

Deploy to a local Anvil network:
```bash
# Terminal 1: Start local blockchain
anvil

# Terminal 2: Deploy contract
forge script script/DeployFundMe.s.sol --rpc-url http://localhost:8545 --broadcast
```

Deploy to testnet (e.g., Sepolia):
```bash
forge script script/DeployFundMe.s.sol --rpc-url $SEPOLIA_RPC_URL --private-key $PRIVATE_KEY --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY
```

### Code Quality

Format code:
```bash
forge fmt
```

View gas snapshots:
```bash
forge snapshot
```

## Configuration

The `HelperConfig.s.sol` script handles network-specific configurations, including selecting the appropriate Chainlink price feed aggregator for different networks.

## Environment Variables

Create a `.env` file with:
```
SEPOLIA_RPC_URL=<your_rpc_url>
PRIVATE_KEY=<your_private_key>
ETHERSCAN_API_KEY=<your_etherscan_key>
```

## Dependencies

- **Chainlink Contracts**: For AggregatorV3Interface to access real-time price feeds
- **Forge Standard Library**: Foundry testing utilities and helpers

## Security Notes

- Only the contract owner can withdraw funds
- Minimum contribution of $5 USD prevents dust attacks
- Uses call over transfer for safer fund withdrawals
- Implements custom errors for gas efficiency

## Learning Resources

- [Foundry Documentation](https://book.getfoundry.sh/)
- [Chainlink Price Feeds](https://docs.chain.link/data-feeds)
- [Solidity Best Practices](https://docs.soliditylang.org/)
