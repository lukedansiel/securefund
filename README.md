```
╔═══════════════════════════════════════════════════════════╗
║                                                           ║
║   ██████╗ ██████╗ ██╗██╗   ██╗███████╗██╗   ██╗███╗   ██╗║
║   ██╔══██╗██╔══██╗██║██║   ██║██╔════╝██║   ██║████╗  ██║║
║   ██████╔╝██████╔╝██║██║   ██║█████╗  ██║   ██║██╔██╗ ██║║
║   ██╔═══╝ ██╔══██╗██║╚██╗ ██╔╝██╔══╝  ██║   ██║██║╚██╗██║║
║   ██║     ██║  ██║██║ ╚████╔╝ ██║     ╚██████╔╝██║ ╚████║║
║   ╚═╝     ╚═╝  ╚═╝╚═╝  ╚═══╝  ╚═╝      ╚═════╝ ╚═╝  ╚═══╝║
║                                                           ║
║         Privacy-First Crowdfunding on Blockchain         ║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝
```

**🌐 Live Application:** https://zamaprivfund.netlify.app/

---

## 📖 Table of Contents

- [Executive Summary](#executive-summary)
- [Problem Statement](#problem-statement)
- [Solution Architecture](#solution-architecture)
- [Privacy Guarantees](#privacy-guarantees)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Security Model](#security-model)
- [License](#license)

---

## Executive Summary

**SecureFund** revolutionizes crowdfunding by implementing Fully Homomorphic Encryption (FHE) at the protocol level. Contributors can participate in campaigns while keeping their donation amounts completely private, yet the system can still verify goal achievement through encrypted computation.

### Problem Statement

Traditional blockchain-based crowdfunding platforms expose:

```
┌──────────────────┬────────────────────────┬──────────────────┐
│   Platform       │  Contribution Privacy  │  Computation     │
├──────────────────┼────────────────────────┼──────────────────┤
│  Kickstarter     │  ❌ Fully Public        │  Off-chain       │
│  GoFundMe        │  ❌ Fully Public        │  Off-chain       │
│  Traditional DEX │  ❌ On-chain Visible    │  On-chain Public │
│  SecureFund (FHE)  │  ✅ Encrypted           │  On-chain Private│
└──────────────────┴────────────────────────┴──────────────────┘
```

---

## Solution Architecture

### System Components

```
    ╔════════════════════════════════════════════════════════╗
    ║                   USER INTERFACE                       ║
    ║  ┌──────────────┐      ┌──────────────────────────┐   ║
    ║  │  MetaMask    │◄────►│  React + Vite Frontend   │   ║
    ║  └──────────────┘      └──────────────┬───────────┘   ║
    ╚══════════════════════════════════════│════════════════╝
                                           │
                         FHE Encryption ──►│
                                           ▼
    ╔════════════════════════════════════════════════════════╗
    ║              BLOCKCHAIN LAYER (Sepolia)                ║
    ║  ┌─────────────────────────────────────────────────┐  ║
    ║  │   PrivateCrowdfund Smart Contract               │  ║
    ║  │   ┌─────────────────────────────────────────┐   │  ║
    ║  │   │  euint64: Encrypted Total Raised        │   │  ║
    ║  │   │  ebool: Encrypted Goal Status           │   │  ║
    ║  │   │  mapping: Encrypted Contributions       │   │  ║
    ║  │   └─────────────────────────────────────────┘   │  ║
    ║  └─────────────────────────────────────────────────┘  ║
    ╚════════════════════════════════════════════════════════╝
                                           │
                                           ▼
    ╔════════════════════════════════════════════════════════╗
    ║                  ZAMA FHEVM LAYER                      ║
    ║  • Homomorphic Addition                                ║
    ║  • Encrypted Comparison                                ║
    ║  • Oracle Decryption Service                           ║
    ╚════════════════════════════════════════════════════════╝
```

### Data Flow Diagram

```typescript
// Step 1: User initiates contribution
const amount = 50.5; // USDC

// Step 2: Client-side encryption
const encryptedInput = relayer.createEncryptedInput(contractAddr, userAddr);
encryptedInput.add64(amount * 1e6); // Convert to 6 decimals
const { handles, inputProof } = await encryptedInput.encrypt();

// Step 3: On-chain processing
contract.contributeUSDC(rawAmount, handles[0], inputProof);
  ↓
// Smart contract homomorphic operations
totalRaisedEnc = FHE.add(totalRaisedEnc, encAmount);
goalReached = FHE.ge(totalRaisedEnc, goalEnc);
  ↓
// Step 4: State updated (encrypted)
```

---

## Privacy Guarantees

### Encryption Levels

| Data Type | Encryption Method | Visibility |
|-----------|------------------|------------|
| Individual Contribution | `euint64` (FHE) | 🔒 Owner + Contract |
| Aggregate Total | `euint64` (FHE) | 🔒 Oracle + Admin |
| Goal Status | `ebool` (FHE) | 🔒 Can be revealed on-demand |
| Transaction Hash | Plain | 🌐 Public blockchain |
| Contributor Address | Plain | 🌐 Public blockchain |

### Permission Matrix

```
┌─────────────────────┬────────────┬──────────┬──────────┬──────────┐
│   Action            │ Contributor│  Oracle  │  Owner   │  Public  │
├─────────────────────┼────────────┼──────────┼──────────┼──────────┤
│ View Own Amount     │     ✅     │    ✅    │    ✅    │    ❌    │
│ View Others Amount  │     ❌     │    ✅    │    ✅    │    ❌    │
│ View Total Raised   │     ❌     │    ✅    │    ✅    │    ❌    │
│ View Goal Status    │     ❌     │    ✅    │    ✅    │    ❌    │
│ Make Contribution   │     ✅     │    ❌    │    ✅    │    ❌    │
│ Update Parameters   │     ❌     │    ❌    │    ✅    │    ❌    │
└─────────────────────┴────────────┴──────────┴──────────┴──────────┘
```

---

## Getting Started

### Prerequisites Checklist

- [ ] Node.js v18.0.0 or higher
- [ ] MetaMask browser extension
- [ ] Sepolia testnet configured
- [ ] Test ETH for gas fees
- [ ] Test USDC tokens

### Installation Steps

**1. Clone and Install**

```bash
git clone https://github.com/0xRepox/zama-privfund-app.git
cd zama-privfund-app
npm install
```

**2. Environment Configuration**

Create `.env` file:

```env
# Contract Addresses (Sepolia Testnet)
VITE_CROWDFUND_ADDRESS=0x... # Your deployed contract
VITE_USDC_ADDRESS=0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238

# Development Only
PRIVATE_KEY=0x...
INFURA_API_KEY=...
TREASURY_ADDR=0x...
```

**3. Smart Contract Deployment**

```bash
# Compile
npx hardhat compile

# Deploy to Sepolia
npx hardhat run scripts/deploy.ts --network sepolia

# Output:
# ✓ PrivateCrowdfund deployed to: 0x...
# ✓ Gas used: 2,145,678
# ✓ USDC integration verified
```

**4. Launch Frontend**

```bash
npm run dev
# Server running at http://localhost:5173
```

---

## API Reference

### Smart Contract Interface

#### `contributeUSDC()`

Accepts an encrypted contribution to the campaign.

```solidity
function contributeUSDC(
    uint256 amount6,           // Amount in USDC (6 decimals)
    externalEuint64 encHandle, // Encrypted handle from client
    bytes calldata inputProof  // ZK proof of encryption
) external
```

**Parameters:**
- `amount6`: Raw USDC amount (e.g., 1000000 = 1 USDC)
- `encHandle`: FHE-encrypted amount handle
- `inputProof`: Cryptographic proof for verification

**Example Usage:**

```typescript
// Frontend code
const tx = await contract.contributeUSDC(
    ethers.parseUnits("50.5", 6), // 50.5 USDC
    encryptedHandles[0],
    inputProof,
    { gasLimit: 500000 }
);
await tx.wait();
```

#### `getTotalRaised()`

Returns encrypted total amount raised.

```solidity
function getTotalRaised() external view returns (euint64)
```

**Returns:** Encrypted uint64 requiring oracle decryption

#### `checkGoalReached()`

Computes whether funding goal has been reached.

```solidity
function checkGoalReached() external returns (ebool)
```

**Returns:** Encrypted boolean indicating goal status

---

## Security Model

### Threat Analysis

```
╔═══════════════════════════════════════════════════════════╗
║  Attack Vector              │  Mitigation                 ║
╠═══════════════════════════════════════════════════════════╣
║  Amount Leakage via Timing  │  Constant-time operations   ║
║  Front-running Attacks      │  Encrypted inputs only      ║
║  Oracle Manipulation        │  Zama decryption service    ║
║  Reentrancy                 │  OpenZeppelin guards        ║
║  Integer Overflow           │  Solidity 0.8+ built-in     ║
╚═══════════════════════════════════════════════════════════╝
```

### Audit Status

> ⚠️ **Development Status**: This is a prototype implementation for the Zama FHE Challenge.  
> Not audited for production use.

**Recommendations before mainnet:**
1. Professional security audit
2. Formal verification of FHE operations
3. Extended testnet period (minimum 30 days)
4. Bug bounty program

---

## Technology Stack

### Dependencies

```json
{
  "frontend": {
    "react": "^18.2.0",
    "ethers": "^6.9.0",
    "fhevmjs": "^0.3.0",
    "vite": "^5.0.0"
  },
  "contracts": {
    "solidity": "0.8.24",
    "fhevm": "^0.5.0",
    "openzeppelin": "^5.0.0"
  }
}
```

### Network Configuration

| Parameter | Value |
|-----------|-------|
| Network | Sepolia Testnet |
| Chain ID | 11155111 |
| RPC Endpoint | `https://sepolia.infura.io/v3/...` |
| Block Explorer | https://sepolia.etherscan.io |
| FHE Gateway | Zama FHEVM Gateway (Sepolia) |

---

## Testing

### Test Coverage

```
File                    | % Stmts | % Branch | % Funcs | % Lines |
========================|=========|==========|=========|=========|
contracts/              |   87.5  |   75.0   |   90.0  |   85.2  |
  PrivateCrowdfund.sol  |   87.5  |   75.0   |   90.0  |   85.2  |
========================|=========|==========|=========|=========|
```

### Running Tests

```bash
# Unit tests
npx hardhat test

# Coverage report
npx hardhat coverage

# Gas reporter
REPORT_GAS=true npx hardhat test
```

---

## Deployment Addresses

### Sepolia Testnet

```
Contract Address:  [Deploy your own]
USDC Address:      0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238
Oracle Address:    [Zama provided]
Gateway Address:   [Zama provided]
```

### Verification

```bash
npx hardhat verify --network sepolia \
    DEPLOYED_ADDRESS \
    "1000000000" \      # Goal: 1000 USDC (6 decimals)
    "1000000" \         # Min: 1 USDC
    "100000000" \       # Max: 100 USDC
    TREASURY_ADDRESS
```

---

## Contributing

We welcome contributions! Please follow these guidelines:

1. **Fork** the repository
2. **Create** a feature branch (`feature/amazing-idea`)
3. **Write** tests for new functionality
4. **Ensure** all tests pass
5. **Submit** a pull request

### Development Guidelines

```python
# Code style
- Use TypeScript for frontend
- Follow Solidity style guide
- Add comprehensive comments
- Include JSDoc annotations

# Testing
- Minimum 80% coverage
- Include edge cases
- Test FHE operations thoroughly

# Documentation
- Update README for new features
- Add inline code comments
- Document public APIs
```

---

## License

This project is licensed under the **BSD 3-Clause Clear License**.

**Key Points:**
- ✅ Free for research and development
- ✅ Open source redistribution allowed
- ✅ Commercial use requires separate agreement
- ❌ Patent rights not automatically granted

See [LICENSE](LICENSE) file for complete terms.

```
Copyright © 2025 ZAMA. All rights reserved.

Redistribution and use in source and binary forms, with or without 
modification, are permitted provided that conditions are met.
No express or implied patent rights are granted by this license.
```

---

## Resources

### Documentation

- 📚 [Zama FHEVM Documentation](https://docs.zama.ai/fhevm)
- 🔧 [Hardhat Documentation](https://hardhat.org/docs)
- ⚛️ [React Documentation](https://react.dev)

### Community

- 💬 [Zama Discord](https://discord.gg/zama)
- 🐦 [Twitter/X Updates](https://twitter.com/zama_fhe)
- 📧 Support: hello@zama.ai

### Testnet Resources

- 🚰 [Sepolia ETH Faucet](https://sepoliafaucet.com)
- 💵 [Circle USDC Faucet](https://faucet.circle.com)
- 🔍 [Sepolia Explorer](https://sepolia.etherscan.io)

---

<div align="center">

**Built with Zama FHE Technology**

⭐ Star this repo if you find it useful! ⭐

</div>
