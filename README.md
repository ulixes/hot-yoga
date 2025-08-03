# Hot Yoga Teacher Profile dApp

A decentralized application for hot yoga teachers to create verified on-chain profiles using Instagram account verification through vlayer's Web Proof technology.

## Features

- **Instagram Verification**: Prove ownership of Instagram accounts using vlayer Web Proofs
- **Teacher Profiles**: Non-transferable NFTs representing teacher identities
- **Profile Management**: Update bio, specialization, and active status
- **Web3 Integration**: Seamless wallet connection and on-chain interactions
- **Privacy-Preserving**: Only necessary data is published on-chain

## Quick Start

### Prerequisites

- [Bun](https://bun.sh/) runtime
- [Foundry](https://book.getfoundry.sh/getting-started/installation) for smart contracts
- [vlayer CLI](https://docs.vlayer.xyz/quickstart) 
- Web3 wallet (MetaMask, etc.)
- vlayer browser extension (for web proofs)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/hot-yoga.git
   cd hot-yoga
   ```

2. Install dependencies:
   ```bash
   bun install
   cd vlayer && bun install
   ```

3. Build contracts:
   ```bash
   forge build
   ```

### Deployment

1. Deploy to testnet:
   ```bash
   cd vlayer
   bun run deploy:testnet
   ```

2. Update environment variables in `vlayer/.env`:
   ```env
   VITE_INSTAGRAM_PROVER_ADDRESS=0x...
   VITE_VERIFIER_ADDRESS=0x...
   ```

3. Run the application:
   ```bash
   bun run web:testnet
   ```

## Architecture

### Smart Contracts

- **InstagramProofProver.sol**: Verifies Instagram API responses off-chain
- **HotYogaTeacherVerifier.sol**: Manages teacher profile NFTs on-chain

### Frontend

- React + TypeScript application
- vlayer SDK integration for web proofs
- wagmi + viem for Web3 interactions

## Documentation

- [Instagram Proof Implementation](./docs/INSTAGRAM_PROOF_IMPLEMENTATION.md) - Detailed technical documentation
- [vlayer Documentation](https://docs.vlayer.xyz) - Official vlayer documentation

## Development

### Foundry Commands

```bash
# Build contracts
forge build

# Run tests
forge test

# Format code
forge fmt

# Gas snapshots
forge snapshot
```

### Frontend Development

```bash
# Development server
cd vlayer
bun run web:dev

# Run tests
bun run test:unit

# Lint code
bun run lint:solidity
```

## License

MIT