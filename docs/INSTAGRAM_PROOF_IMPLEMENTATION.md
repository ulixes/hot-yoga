# Instagram Proof Implementation for Hot Yoga Teacher Profiles

## Overview

This implementation allows hot yoga teachers to verify their Instagram accounts and create on-chain profiles using vlayer's Web Proof technology.

## Architecture

### 1. vlayer Services

#### Service Types
- **Prover Service**: Executes smart contracts off-chain in zkEVM environment
- **Indexer Service**: Provides storage proofs and historical blockchain data
- **Notary Service**: Participates in TLS sessions to cryptographically attest web communications
- **WebSocket Proxy**: Facilitates WebSocket connections for TLS Notary protocol

#### Network Differences

**Testnet (FAKE Mode)**
- No actual cryptographic proving
- Fast execution for development
- Free to use
- Vulnerable to malicious provers
- Endpoints: `https://stable-fake-prover.vlayer.xyz`

**Mainnet (GROTH16 Mode)**
- Real zero-knowledge proofs
- Computationally intensive
- Cryptographically secure
- Production-ready
- Endpoints: `https://stable-prod-prover.vlayer.xyz`

## Implementation Details

### Smart Contracts

#### InstagramProofProver.sol
```solidity
contract InstagramProofProver is Prover {
    // Verifies Instagram API responses
    // Extracts username from authenticated session
    // Returns proof with Instagram handle
}
```

**Key Features:**
- Verifies Instagram API endpoint: `https://www.instagram.com/api/v1/users/web_profile_info/?username=*`
- Extracts username from JSON response
- Returns cryptographic proof

#### HotYogaTeacherVerifier.sol
```solidity
contract HotYogaTeacherVerifier is Verifier, ERC721 {
    // Non-transferable NFT for teacher profiles
    // Links Instagram handle to wallet address
    // Manages teacher profiles
}
```

**Key Features:**
- Non-transferable NFT (soulbound)
- One profile per wallet address
- One profile per Instagram handle
- Profile management (bio, specialization)
- Active/inactive status

### Frontend Integration

#### useInstagramAccountProof Hook
React hook that manages the Instagram verification flow:
1. Initiates web proof via browser extension
2. Handles prover interaction
3. Manages proof generation lifecycle

## User Flow

1. **Connect Wallet**: User connects their Web3 wallet
2. **Enter Instagram Handle**: User inputs their Instagram username
3. **Browser Extension**: 
   - Opens Instagram login page
   - User logs in with credentials
   - Extension captures API response
4. **Proof Generation**:
   - Web proof sent to vlayer prover
   - Off-chain verification in zkEVM
   - Cryptographic proof generated
5. **On-chain Verification**:
   - Proof submitted to verifier contract
   - Teacher profile NFT minted
   - Profile linked to wallet address

## Deployment Guide

### Prerequisites
- Node.js and Bun installed
- Foundry for smart contract compilation
- vlayer CLI installed
- Web3 wallet (MetaMask, etc.)

### Environment Variables
```env
VITE_INSTAGRAM_PROVER_ADDRESS=0x... # Deployed InstagramProofProver address
VITE_VERIFIER_ADDRESS=0x...         # Deployed HotYogaTeacherVerifier address
VITE_CHAIN_NAME=baseSepolia        # Target chain
VITE_GAS_LIMIT=1000000             # Gas limit for prover
```

### Deployment Steps

1. **Build Contracts**
   ```bash
   forge build
   ```

2. **Deploy to Testnet**
   ```bash
   cd vlayer
   bun run deploy:testnet
   ```

3. **Update Environment Variables**
   Update `.env` with deployed contract addresses

4. **Run Frontend**
   ```bash
   bun run web:testnet
   ```

## API Endpoints

### Instagram API
- **Endpoint**: `https://www.instagram.com/api/v1/users/web_profile_info/?username={username}`
- **Method**: GET
- **Authentication**: Required (browser cookies)
- **Response Format**: JSON containing user profile data

## Security Considerations

1. **Trust Assumptions**:
   - Notary server is trusted (currently operated by vlayer)
   - Instagram's TLS certificate chain is verified
   - Web proofs cannot be forged without notary collusion

2. **Privacy**:
   - Request headers are redacted
   - Only necessary data is published on-chain
   - Private inputs remain off-chain

3. **Profile Security**:
   - Non-transferable NFTs prevent impersonation
   - One profile per address prevents duplicates
   - Instagram handle uniqueness enforced

## Future Enhancements

1. **Additional Social Platforms**
   - Facebook verification
   - LinkedIn profiles
   - YouTube channels

2. **Enhanced Profiles**
   - Certification verification
   - Student reviews
   - Class scheduling

3. **Decentralized Notary**
   - Multiple notary servers
   - Decentralized trust model
   - Enhanced security

## Troubleshooting

### Common Issues

1. **Extension Not Working**
   - Ensure vlayer extension is installed
   - Check if Instagram is logged in
   - Verify API endpoint is accessible

2. **Proof Generation Fails**
   - Check network connectivity
   - Verify prover service is running
   - Ensure sufficient gas limit

3. **Contract Deployment Issues**
   - Verify Foundry installation
   - Check soldeer dependencies
   - Ensure correct network configuration

## Resources

- [vlayer Documentation](https://docs.vlayer.xyz)
- [Web Proofs Guide](https://docs.vlayer.xyz/web-proofs)
- [GitHub Repository](https://github.com/yourusername/hot-yoga)