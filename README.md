# Foundry Account Abstraction (ERC-4337)

A production-ready implementation of **ERC-4337 Account Abstraction** supporting both **Ethereum** and **zkSync Era** networks. This project demonstrates advanced smart contract development with cross-chain compatibility, comprehensive testing, and automated deployment scripts.

## 🎯 Project Overview

This project implements minimal smart contract wallets (smart accounts) that enable account abstraction on EVM-compatible chains. Users can execute transactions with custom validation logic, gasless transactions (via paymasters), and enhanced security features beyond traditional EOAs (Externally Owned Accounts).

### Key Features

- ✅ **Dual-Chain Support**: Native implementations for both Ethereum (ERC-4337) and zkSync Era
- ✅ **Smart Contract Wallets**: User-controlled accounts with programmable validation logic
- ✅ **ERC-4337 Compliant**: Full implementation of the account abstraction standard
- ✅ **Signature Verification**: ECDSA signature validation using OpenZeppelin's cryptography libraries
- ✅ **EntryPoint Integration**: Seamless interaction with ERC-4337 EntryPoint contracts
- ✅ **Modular Architecture**: Clean separation of concerns with reusable components
- ✅ **Comprehensive Testing**: Full test coverage for all critical functionality
- ✅ **Automated Deployment**: Production-ready scripts with multi-network support
- ✅ **Gas Optimization**: IR-optimized compilation for reduced deployment and execution costs

## 🏗️ Architecture

### Ethereum Implementation

The `MinimalAccount.sol` contract implements the `IAccount` interface from the ERC-4337 standard, providing:

- **Validation Logic**: Verifies user operations with ECDSA signatures
- **Execution Logic**: Executes approved transactions on behalf of users
- **EntryPoint Integration**: Works with the canonical EntryPoint contract
- **Owner Management**: Ownable pattern for account control
- **Security Modifiers**: Restricts access to sensitive functions

**Key Components:**
```solidity
contract MinimalAccount is IAccount, Ownable {
    - validateUserOp()      // Validates signatures and approves operations
    - execute()             // Executes calls to external contracts
    - requireFromEntryPoint // Security modifier for EntryPoint calls
}
```

### zkSync Era Implementation

The `ZkMinimalAccount.sol` contract adapts account abstraction for zkSync's native AA system:

- **Native zkSync AA**: Uses zkSync's built-in account abstraction features
- **Bootloader Integration**: Interacts with zkSync's bootloader for transaction processing
- **System Contracts**: Leverages zkSync system contracts (NonceHolder, Deployer)
- **Transaction Validation**: Validates zkSync-specific transaction formats
- **Payment Logic**: Handles fee payments to the bootloader

**Key Components:**
```solidity
contract ZkMinimalAccount is IAccount, Ownable {
    - validateTransaction()     // zkSync transaction validation
    - executeTransaction()      // zkSync transaction execution
    - payForTransaction()       // Fee payment to bootloader
    - requireFromBootloader     // Security modifier for bootloader calls
}
```

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| **Framework** | Foundry (forge, cast, anvil) |
| **Languages** | Solidity ^0.8.24 |
| **Standards** | ERC-4337 (Account Abstraction) |
| **Libraries** | OpenZeppelin Contracts, Account Abstraction, Foundry Era Contracts |
| **Networks** | Ethereum, Sepolia, zkSync Era, zkSync Sepolia |
| **Tools** | Git, VS Code, Foundry, zkSync CLI |
| **Testing** | Forge Standard Library, Fork Testing |

## 📁 Project Structure

```
foundry-account-abstraction/
├── src/
│   ├── ethereum/
│   │   └── MinimalAccount.sol          # ERC-4337 implementation
│   └── zksync/
│       └── ZkMinimalAccount.sol        # zkSync native AA implementation
├── test/
│   ├── ethereum/
│   │   └── MinimalAccountTest.t.sol    # Ethereum test suite
│   └── zksync/
│       └── ZkMinimalAccountTest.t.sol  # zkSync test suite
├── script/
│   ├── DeployMinimal.s.sol             # Deployment script
│   ├── HelperConfig.s.sol              # Multi-network configuration
│   └── SendPackedUserOp.s.sol          # UserOperation sender script
├── lib/
│   ├── account-abstraction/            # ERC-4337 reference implementation
│   ├── openzeppelin-contracts/         # OpenZeppelin libraries
│   ├── foundry-era-contracts/          # zkSync system contracts
│   └── forge-std/                      # Foundry standard library
└── foundry.toml                        # Foundry configuration (multi-profile)
```

## 🚀 Getting Started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation) (forge 0.2.0+)
- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/) (optional, for additional tooling)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/foundry-account-abstraction.git
cd foundry-account-abstraction
```

2. **Install dependencies**
```bash
forge install
```

3. **Build contracts**
```bash
# Build Ethereum contracts
forge build

# Build zkSync contracts
forge build --zksync
```

### Configuration

Create a `.env` file in the root directory:

```env
# Private Keys (Never commit real keys!)
PRIVATE_KEY=your_private_key_here

# RPC URLs
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/your_api_key
ZKSYNC_SEPOLIA_RPC_URL=https://sepolia.era.zksync.dev

# Block Explorers
ETHERSCAN_API_KEY=your_etherscan_api_key
```

## 🧪 Testing

### Run Ethereum Tests
```bash
forge test
```

### Run zkSync Tests
```bash
forge test --zksync
```

### Run Tests with Verbosity
```bash
# Show detailed logs
forge test -vvv

# Show all traces
forge test -vvvv
```

### Run Specific Test
```bash
forge test --match-test testNameHere -vvv
```

### Gas Reports
```bash
forge test --gas-report
```

## 📦 Deployment

### Deploy to Ethereum Sepolia

```bash
forge script script/DeployMinimal.s.sol:DeployMinimal \
    --rpc-url $SEPOLIA_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast \
    --verify \
    --etherscan-api-key $ETHERSCAN_API_KEY
```

### Deploy to zkSync Sepolia

```bash
forge script script/DeployMinimal.s.sol:DeployMinimal \
    --rpc-url $ZKSYNC_SEPOLIA_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast \
    --zksync
```

### Local Testing with Anvil

```bash
# Terminal 1: Start local node
anvil

# Terminal 2: Deploy to local network
forge script script/DeployMinimal.s.sol:DeployMinimal \
    --rpc-url http://localhost:8545 \
    --private-key $PRIVATE_KEY \
    --broadcast
```

## 🔐 Security Considerations

This implementation includes several security features:

- **Access Control**: Ownable pattern restricts critical functions
- **Entry Point Validation**: Only authorized EntryPoint can execute operations
- **Signature Verification**: ECDSA cryptography validates user operations
- **Reentrancy Protection**: State changes follow checks-effects-interactions pattern
- **Error Handling**: Custom errors for gas-efficient reverts

### Security Audits

⚠️ **Note**: This is an educational/portfolio project. For production use:
- Conduct thorough security audits
- Implement additional validation and rate limiting
- Consider formal verification
- Follow best practices from OpenZeppelin and ERC-4337 documentation

## 📚 Key Concepts Demonstrated

### Smart Contract Development
- ✅ ERC-4337 standard implementation
- ✅ Interface implementation and inheritance
- ✅ Advanced Solidity patterns (modifiers, events, errors)
- ✅ OpenZeppelin library integration
- ✅ Cross-chain development (Ethereum & zkSync)

### Testing & Development
- ✅ Comprehensive unit testing with Foundry
- ✅ Fork testing against live networks
- ✅ Mocking and helpers for isolated tests
- ✅ Gas optimization and profiling

### DevOps & Deployment
- ✅ Automated deployment scripts
- ✅ Multi-network configuration management
- ✅ Environment variable management
- ✅ Contract verification on block explorers

### Blockchain Concepts
- ✅ Account abstraction and smart wallets
- ✅ User operations and bundlers
- ✅ Paymasters and gasless transactions
- ✅ Signature validation and cryptography
- ✅ Layer 2 scaling solutions (zkSync)

## 🔍 Code Highlights

### Signature Validation (Ethereum)
```solidity
function validateUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash, uint256 missingAccountFunds)
    external
    requireFromEntryPoint
    returns (uint256 validationData)
{
    validationData = _validateSignature(userOp, userOpHash);
    _payPrefund(missingAccountFunds);
}
```

### Transaction Execution (zkSync)
```solidity
function executeTransaction(bytes32, bytes32, Transaction calldata _transaction)
    external
    payable
    requireFromBootloaderOrOwner
{
    _transaction.processTransaction();
    address to = address(uint160(_transaction.to));
    uint128 value = Utils.safeCastToU128(_transaction.value);
    bytes memory data = _transaction.data;
    _execute(to, value, data);
}
```

## 📖 Learning Resources

- [ERC-4337 Specification](https://eips.ethereum.org/EIPS/eip-4337)
- [Account Abstraction Documentation](https://docs.alchemy.com/docs/account-abstraction-overview)
- [Foundry Book](https://book.getfoundry.sh/)
- [zkSync Documentation](https://docs.zksync.io/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)

## 🎓 Skills Demonstrated

This project showcases proficiency in:

- **Solidity Development**: Advanced smart contract programming
- **Account Abstraction**: Understanding of ERC-4337 and modern wallet architecture
- **Multi-Chain Development**: Ethereum and zkSync Era implementations
- **Testing**: Comprehensive test coverage with Foundry
- **Security**: Following best practices and secure coding patterns
- **DevOps**: Automated deployment and configuration management
- **Documentation**: Clear code comments and project documentation
- **Git & Version Control**: Professional repository management

## 🤝 Contributing

This is a personal portfolio project, but feedback and suggestions are welcome! Feel free to:

- Open issues for bugs or suggestions
- Submit pull requests for improvements
- Star the repository if you find it useful

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Contact

**Guillem Navarra Panos**

- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- Email: your.email@example.com

---

**⭐ If you find this project interesting, please consider giving it a star!**

Built with ❤️ using Foundry and Solidity
