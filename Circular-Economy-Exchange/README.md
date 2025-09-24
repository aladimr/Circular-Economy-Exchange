# Circular Economy Exchange Smart Contract

A decentralized platform for trading recycled materials and upcycled goods built on the Stacks blockchain using Clarity smart contracts.

## Overview

The Circular Economy Exchange enables sustainable commerce by facilitating the trade of recycled materials and upcycled goods. The platform promotes environmental responsibility through blockchain technology, ensuring transparent and secure transactions while incentivizing circular economy practices.

## Features

### Core Functionality
- **User Registration**: Register participants with reputation tracking
- **Material Listings**: Create detailed listings for recycled/upcycled materials
- **Secure Trading**: Purchase materials with built-in escrow system
- **Certification System**: Add sustainability certifications to listings
- **Reputation System**: Track user reliability and trade history
- **Platform Fees**: Configurable fee structure for platform sustainability

### Material Categories
1. **Plastic** - Recycled plastic materials
2. **Metal** - Scrap and recycled metals
3. **Textile** - Recycled fabrics and materials
4. **Electronic** - E-waste and electronic components
5. **Organic** - Compostable and organic waste
6. **Upcycled** - Creative upcycled products

## Smart Contract Structure

### Data Maps
- **users**: User profiles with reputation scores
- **listings**: Material listings with detailed information
- **transactions**: Complete transaction history
- **certifications**: Sustainability certifications
- **escrow**: Secure payment escrow system

### Key Constants
- `CATEGORY_PLASTIC`: u1
- `CATEGORY_METAL`: u2
- `CATEGORY_TEXTILE`: u3
- `CATEGORY_ELECTRONIC`: u4
- `CATEGORY_ORGANIC`: u5
- `CATEGORY_UPCYCLED`: u6

## Public Functions

### User Management
```clarity
(register-user (name (string-ascii 50)))
```
Register a new user on the platform with a display name.

### Listing Management
```clarity
(create-listing 
  (title (string-ascii 100))
  (description (string-ascii 500))
  (category uint)
  (material-type (string-ascii 50))
  (quantity uint)
  (unit (string-ascii 20))
  (price-per-unit uint)
  (is-recyclable bool)
  (sustainability-score uint)
  (location (string-ascii 100)))
```
Create a new material listing with comprehensive details.

### Trading Functions
```clarity
(purchase-material (listing-id uint) (quantity uint))
```
Purchase materials from active listings with automatic fee calculation.

```clarity
(create-escrow (listing-id uint) (amount uint))
(release-escrow (escrow-id uint))
```
Secure escrow system for high-value transactions.

### Certification System
```clarity
(add-certification 
  (listing-id uint)
  (cert-type (string-ascii 50))
  (issuer (string-ascii 100))
  (valid-until uint))
```
Add sustainability certifications to material listings.

## Read-Only Functions

- `get-listing`: Retrieve listing details
- `get-user-profile`: Get user information and reputation
- `get-transaction`: View transaction history
- `get-certification`: Check certification details
- `get-escrow-details`: View escrow information
- `get-platform-fee`: Current platform fee rate

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| u100 | ERR_NOT_AUTHORIZED | User not authorized for action |
| u101 | ERR_LISTING_NOT_FOUND | Listing ID does not exist |
| u102 | ERR_INSUFFICIENT_FUNDS | Insufficient STX balance |
| u103 | ERR_INVALID_PRICE | Invalid price parameters |
| u104 | ERR_LISTING_ALREADY_SOLD | Listing is no longer active |
| u105 | ERR_CANNOT_BUY_OWN_LISTING | Cannot purchase own listing |
| u106 | ERR_INVALID_QUANTITY | Invalid quantity specified |
| u107 | ERR_USER_NOT_FOUND | User not registered |
| u108 | ERR_ALREADY_REGISTERED | User already registered |

## Deployment

### Prerequisites
- Stacks CLI installed
- Clarinet for local testing
- STX tokens for deployment

### Local Testing
```bash
clarinet console
```

### Deployment Commands
```bash
# Test contract
clarinet test

# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

## Usage Examples

### Register as User
```clarity
(contract-call? .circular-economy-exchange register-user "EcoTrader123")
```

### Create Listing
```clarity
(contract-call? .circular-economy-exchange create-listing
  "Recycled PET Bottles"
  "Clean, sorted PET bottles ready for recycling"
  u1  ;; CATEGORY_PLASTIC
  "PET"
  u1000
  "kg"
  u5000000  ;; 5 STX per kg
  true
  u85  ;; 85% sustainability score
  "Lagos, Nigeria")
```

### Purchase Materials
```clarity
(contract-call? .circular-economy-exchange purchase-material u1 u100)
```

## Economic Model

### Platform Fees
- Default: 2.5% of transaction value
- Fees support platform development and sustainability initiatives
- Configurable by contract owner

### Reputation System
- Users start with 100 reputation points
- +5 points per successful trade as seller
- Reputation affects trust and potential fee discounts

## Security Features

1. **Escrow System**: Secure high-value transactions
2. **Access Control**: Function-level authorization
3. **Input Validation**: Comprehensive parameter checking
4. **Reentrancy Protection**: Safe transfer patterns
5. **Overflow Protection**: Safe arithmetic operations

## Sustainability Impact

- **Material Recovery**: Facilitates recycling and upcycling
- **Waste Reduction**: Diverts materials from landfills
- **Carbon Footprint**: Tracks sustainability scores
- **Circular Economy**: Promotes reuse and regeneration
- **Transparency**: Blockchain-based transaction history

## Development Roadmap

### Phase 1 (Current)
- ✅ Core trading functionality
- ✅ User registration and profiles
- ✅ Basic certification system
- ✅ Escrow for secure transactions

### Phase 2 (Planned)
- [ ] Advanced reputation algorithms
- [ ] Multi-token support (SIP-10)
- [ ] Automated market makers
- [ ] Carbon credit integration
- [ ] Mobile app integration

### Phase 3 (Future)
- [ ] Cross-chain compatibility
- [ ] AI-powered material matching
- [ ] IoT sensor integration
- [ ] Global shipping coordination
- [ ] Impact measurement tools

## Contributing

1. Fork the repository
2. Create feature branch
3. Test thoroughly with Clarinet
4. Submit pull request with detailed description

## License

MIT License - See LICENSE file for details

## Support

For support and questions:
- GitHub Issues: Report bugs and feature requests
- Documentation: Check inline code comments
- Community: Join our Discord for discussions

## Acknowledgments

- Stacks Foundation for blockchain infrastructure
- Clarity language development team
- Circular economy research community
- Environmental sustainability advocates