# FraudBlock — Blockchain Product Authenticity Verification

FraudBlock is a blockchain-based prototype for identifying counterfeit products using QR codes and Ethereum smart contracts. It demonstrates how product information can be recorded and checked against a local blockchain through a web interface.

## Features
- Blockchain-backed product authenticity verification
- QR code-based product identification
- Smart contract interaction through a connected wallet
- Local development blockchain and browser-based interface

## Technology stack
- Solidity 0.5.16 and Ethereum smart contracts
- Truffle 5.6.7 and Ganache 7.5.0
- Web3.js 1.7.4, JavaScript and MetaMask
- Node.js and npm

## Getting started
The original project targets a legacy Node.js 16 toolchain. Use an isolated local development environment; this is not a production deployment guide.

1. Clone the repository and enter `FraudBlock-main/`.
2. Install the project dependencies with `npm install`.
3. Start a local Ganache workspace configured for port `7545`, matching `truffle-config.js`.
4. Configure MetaMask for the local test network and use a disposable test account only.
5. From the project folder, compile and deploy the contracts, then start the web interface:

```bash
truffle compile
truffle migrate
npm run dev
```

Connect your local test wallet when prompted. Do not use a funded wallet or real private keys.

## Project structure
- [`contracts/`](FraudBlock-main/contracts/) — Solidity contract source
- [`migrations/`](FraudBlock-main/migrations/) — deployment scripts
- [`src/`](FraudBlock-main/src/) — web interface
- [`qr/`](FraudBlock-main/qr/) — QR-related project files
- [`Documents/`](FraudBlock-main/Documents/) — supporting documentation

## Further information
See the [original project README](FraudBlock-main/README.md) for detailed requirements and setup, and the [included license](FraudBlock-main/LICENSE) for usage terms.

This is a demonstration project; blockchain records alone do not guarantee the authenticity of a physical product.
