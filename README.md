# Hybrid ZKP-Merkle Framework for Secure and Regulation-Compliant E-Governance Identity Verification

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Framework: Circom/SnarkJS](https://img.shields.io/badge/Framework-Circom%20%2F%20SnarkJS-blue)](https://iden3.io/)
[![Blockchain: EVM-Compatible](https://img.shields.io/badge/Blockchain-EVM--Compatible-green)](https://ethereum.org/)

This repository contains the official implementation of the Hybrid Zero-Knowledge Proof (ZKP) and Merkle Tree Framework, as presented in the doctoral research of Archy Renaldy Pratama Nugraha at IPB University. This system is designed to facilitate secure, private, and scalable identity verification for E-Governance applications.

## 📊 Research Highlights
* Privacy-Preserving: Verifies identity (NIK, Name, DOB) without revealing sensitive raw data to the blockchain.
* Scalable Architecture: Utilizes a 16-level Merkle Tree supporting up to 65,536 unique identities per root.
* Highly Efficient: Optimized circuit with only 8,372 non-linear constraints, ensuring low computational overhead for client-side proving.
* Gas Optimized: Achieves approximately 29.9% gas saving through constant-time on-chain verification ($O(1)$ complexity).

---

## 🛠️ System Requirements

Before reproducing the results, ensure your environment is configured as follows:

1.  Operating System: Windows 10/11 (PowerShell/WSL2), Linux, or macOS.
2.  Node.js: v18.x or later.
3.  Rust & Cargo: Required for compiling the Circom compiler.
4.  Circom Binary: v2.1.0 or later installed in your PATH.
5.  SnarkJS: Must be installed globally:
    ```powershell
    npm install -g snarkjs
    ```

---

## 🚀 Reproduction Guide

Follow these steps to verify the framework's reproducibility as per IEEE standards:

### 1. Installation & Environment Setup
Clone the repository and install the necessary dependencies:
```powershell
npm install

```

### 2. Trusted Setup (Groth16)

Generate the cryptographic keys. This process requires a Powers of Tau (PTAU) file. The setup script is configured for `pot15_final.ptau` (supporting up to 32,768 constraints).

```powershell
# Setup will compile circuits and generate .zkey files
node scripts/setup_merkle.js

```

### 3. Proof Generation (Off-Chain)

Simulate the user-side identity hashing and proof generation:

```powershell
# Step A: Generate sample Merkle Tree and input identity
node scripts/generate_input_merkle.js

# Step B: Generate the ZK Proof and Public Signals
node scripts/generate_proof_merkle.js

```

### 4. Smart Contract Deployment (On-Chain Simulation)

Start a local Ethereum node and deploy the Solidity verifier:

```powershell
# Open a separate terminal and start the node
npx hardhat node

# In the main terminal, deploy the Verifier
npx hardhat run scripts/deploy_verifier.js --network localhost

```

### 5. Final Integration Test

Verify the generated proof against the live Smart Contract on the EVM:

```powershell
npx hardhat run scripts/test_verification.js --network localhost

```

*Expected Output: `✅ SUCCESS: The blockchain has verified your identity privately!*`

---

## 🔬 Technical Specifications (Empirical Data)

| Metric | Measured Value |
| --- | --- |
| Circuit Design | Groth16 zk-SNARKs |
| Non-linear Constraints | 8,372 |
| Linear Constraints | 9,545 |
| Hash Function | Poseidon (Field-optimized) |
| Proof Size | ~725 Characters |
| Public Inputs | 1 (Merkle Root) |
| Private Inputs | 37 (Identity Attributes + Path Elements) |
| Verification Gas Cost | ~200,000 - 240,000 Gas (Deterministic) |

---

## 📁 Repository Structure

* `circuits/`: `.circom` files containing the core ZKP logic and Merkle membership proof.
* `contracts/`: `Verifier.sol` (The "Digital Judge" exported for EVM deployment).
* `scripts/`: Automation for setup, input generation, and deployment.
* `build/`: (Generated) Cryptographic artifacts, witnesses, and verification keys.