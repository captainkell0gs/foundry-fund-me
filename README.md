# Foundry Fund Me

A Solidity smart contract project built with Foundry that allows users to fund a contract using ETH. Contributions must meet a minimum USD value, determined using a Chainlink price feed.

## Features

- Accept ETH donations
- Enforce a minimum USD contribution
- Fetch ETH/USD price data from Chainlink
- Record each funder's contribution
- Owner-only withdrawals
- Unit and integration tests with Foundry
- Deployment and interaction scripts

## Tech Stack

- Solidity
- Foundry
- Chainlink Price Feeds
- Forge Standard Library

## Getting Started

### Prerequisites

- Git
- Foundry

Verify your installation:

```bash
git --version
forge --version
```

### Installation

```bash
git clone https://github.com/<your-username>/foundry-fund-me.git
cd foundry-fund-me
make
```

## Environment Variables

Create a `.env` file:

```env
SEPOLIA_RPC_URL=<your_rpc_url>
PRIVATE_KEY=<your_private_key>
ETHERSCAN_API_KEY=<optional>
```

> **Note:** Never use a wallet containing real funds for development.

## Deploy

```bash
forge script script/DeployFundMe.s.sol \
    --rpc-url $SEPOLIA_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast
```

To verify on Etherscan:

```bash
forge script script/DeployFundMe.s.sol \
    --rpc-url $SEPOLIA_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast \
    --verify \
    --etherscan-api-key $ETHERSCAN_API_KEY
```

## Testing

Run all tests:

```bash
forge test
```

Run a specific test:

```bash
forge test --match-test <TEST_NAME>
```

Run fork tests:

```bash
forge test --fork-url $SEPOLIA_RPC_URL
```

Generate coverage:

```bash
forge coverage
```

## Interacting with the Contract

Fund the contract:

```bash
forge script script/Interactions.s.sol:FundFundMe \
    --rpc-url $SEPOLIA_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast
```

Withdraw funds:

```bash
forge script script/Interactions.s.sol:WithdrawFundMe \
    --rpc-url $SEPOLIA_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast
```

## Gas Snapshot

```bash
forge snapshot
```

## Format Code

```bash
forge fmt
```

## Acknowledgements

This project was built while following the Cyfrin Foundry Solidity course and serves as a personal implementation of the concepts covered.