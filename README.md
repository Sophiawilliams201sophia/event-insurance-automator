# Event Insurance Automator

## Overview

The Event Insurance Automator is a decentralized smart contract system built on the Stacks blockchain using Clarity. This system enables automated event insurance payouts based on external conditions such as weather data, attendance metrics, and other oracle-generated triggers.

## Problem Statement

Traditional event insurance requires manual claims processing, verification, and payout distribution, leading to delays and disputes. Event organizers need a trustless, automated system that can:

- Issue insurance policies for events
- Monitor external conditions via oracle data
- Automatically trigger payouts when conditions are met
- Handle policy expiration and refunds transparently

## Features

### Core Functionality

- **Policy Creation**: Event organizers can create insurance policies with customizable parameters
- **Oracle Integration**: Consumes external data triggers for weather, attendance, and other metrics
- **Automated Payouts**: Distributes insurance payouts automatically when claim conditions are verified
- **Policy Lifecycle Management**: Handles policy activation, expiration, and cancellation
- **Premium Collection**: Collects and manages insurance premiums in STX tokens
- **Claim Verification**: Validates claims against policy conditions and oracle data

### Security Features

- Principal-based access control
- Policy state validation
- Expiration enforcement
- Oracle data verification
- Reentrancy protection

## Technical Architecture

### Smart Contracts

#### insurance-core.clar
The main contract implementing the complete insurance lifecycle:
- Policy registration and management
- Premium payment processing
- Oracle trigger consumption
- Payout calculation and distribution
- Policy expiration logic

### Data Structures

- **Policy Registry**: Maps policy IDs to policy details
- **Oracle Triggers**: Stores verified external condition data
- **Claim Records**: Tracks claim submissions and payouts
- **Premium Pool**: Manages collected premiums and reserves

## Use Cases

1. **Weather-Based Event Insurance**: Concerts or outdoor events protected against rain, extreme temperatures, or storms
2. **Attendance-Based Coverage**: Conferences with minimum attendance guarantees
3. **Multi-Condition Policies**: Complex insurance with multiple triggering conditions

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm
- Basic understanding of Clarity smart contracts

### Installation

```bash
# Clone the repository
git clone https://github.com/Sophiawilliams201sophia/event-insurance-automator.git

# Navigate to project directory
cd event-insurance-automator

# Install dependencies
npm install
```

### Testing

```bash
# Check contract syntax
clarinet check

# Run test suite
npm test
```

## Contract Deployment

Contracts are designed for deployment on Stacks blockchain:

1. **Testnet Deployment**: Test on Stacks testnet first
2. **Mainnet Deployment**: Deploy to production after thorough testing

## Project Structure

```
event-insurance-automator/
├── contracts/
│   └── insurance-core.clar
├── tests/
│   └── insurance-core.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Development Roadmap

- [x] Core policy creation and management
- [x] Oracle data integration
- [x] Automated payout distribution
- [ ] Multi-oracle support
- [ ] Advanced claim dispute resolution
- [ ] Policy marketplace features

## Contributing

This is an open-source project. Contributions are welcome through pull requests.

## License

MIT License

## Disclaimer

This smart contract system is provided as-is for educational and demonstration purposes. Always conduct thorough audits and testing before deploying to production with real funds.

## Contact

For questions or support, please open an issue on GitHub.

---

**Built with Clarity on Stacks Blockchain**
