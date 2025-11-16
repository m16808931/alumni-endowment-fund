
A blockchain-based system for managing alumni donations through transparent pooled investments. This platform enables educational institutions to receive, track, and grow alumni contributions using tokenized shares that represent ownership stakes in the endowment pool.

## Overview

The Alumni Endowment Fund contract provides a decentralized solution for managing institutional endowments. Alumni donors receive tokenized shares proportional to their contributions, while the fund grows through strategic investments and additional donations. All transactions and investment activities are recorded on-chain, ensuring complete transparency and accountability.

## Core Features

### Donation Management
- Accept STX contributions from alumni
- Mint endowment shares proportional to donation amounts
- Track individual donor contributions and share balances
- Support recurring and one-time donations

### Investment Pool
- Pool all donations into a single managed fund
- Track total fund value and performance
- Calculate share prices based on current pool value
- Support fund growth through investment returns

### Share Distribution
- Issue tokenized shares to donors
- Enable share transfers between alumni
- Redemption options for share holders
- Dividend distribution based on share ownership

### Transparent Governance
- Track all fund activities on-chain
- Public visibility of fund performance
- Withdrawal controls for authorized administrators
- Investment allocation tracking

## Technical Architecture

### Data Structures
- **Share Holdings**: Maps alumni addresses to their share balances
- **Donation History**: Records all contributions with timestamps
- **Fund Metrics**: Tracks total pool value, shares outstanding, and performance
- **Investment Records**: Documents fund deployment and returns

### Access Control
- Fund administrators manage investment strategies
- Alumni donors control their share holdings
- Public read access for transparency
- Time-locked withdrawal mechanisms for security

## Use Cases

1. **University Endowments**: Alumni contribute to their alma mater's long-term financial stability
2. **Scholarship Funds**: Pooled donations support student financial aid programs
3. **Research Grants**: Endowment returns fund ongoing research initiatives
4. **Infrastructure Development**: Long-term capital projects financed through fund growth

## Benefits

- **Transparency**: All transactions visible on blockchain
- **Liquidity**: Tokenized shares can be traded or transferred
- **Growth Tracking**: Real-time fund performance metrics
- **Fair Distribution**: Proportional rewards based on contribution size
- **Low Overhead**: Smart contract automation reduces administrative costs

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Basic understanding of Clarity smart contracts
- STX wallet for testing

### Installation
```bash
clarinet console
```

### Testing
```bash
clarinet check
clarinet test
```

## Contract Functions

### Public Functions
- `donate`: Make a contribution to the endowment
- `transfer-shares`: Transfer shares to another alumni
- `redeem-shares`: Convert shares back to STX
- `add-investment-return`: Record investment gains (admin only)

### Read-Only Functions
- `get-share-balance`: Check alumni share holdings
- `get-fund-value`: View current total fund value
- `get-share-price`: Calculate current price per share
- `get-donation-total`: See total contributions by alumni

## Security Considerations

- Multi-signature requirements for large withdrawals
- Time-delayed redemption to prevent manipulation
- Administrator role restrictions
- Share price calculation safeguards

## Future Enhancements

- Multi-asset support beyond STX
- Automated investment strategies
- Governance voting for fund allocation
- Integration with traditional financial systems

## License

MIT License - Educational and research purposes
