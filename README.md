# <p align="center">🛡️ IdentChain: The Biometric Gateway to Web3</p>

<div align="center">
  <img src="IMG_6446.jpg" alt="IdentChain 3D Dashboard" width="500" style="border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.5);">
  
  <br>

  ### ⚡ "Your Identity is Your Key — No More Seed Phrases"
  *A Next-Generation Biometric Wallet built on ERC-4337 (Account Abstraction)*

  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
  [![Standard: ERC-4337](https://img.shields.io/badge/Standard-ERC--4337-gold.svg)](https://eips.ethereum.org/EIPS/eip-4337)
  [![Network: Layer2](https://img.shields.io/badge/Network-Layer2-blueviolet.svg)](#)
</div>

---

## 📝 Executive Summary
**IdentChain** is a non-custodial Smart Contract Wallet designed to onboard the next billion users to the decentralized economy. By leveraging **ERC-4337 (Account Abstraction)**, IdentChain replaces vulnerable 12-word seed phrases with hardware-level security (**FaceID/TouchID**). 

---

## 🌟 Key Innovations

| Feature | Description |
| :--- | :--- |
| **🚫 Zero Seed Phrases** | Secured by **Passkeys (WebAuthn)**. Your phone's Secure Enclave is your private key. |
| **⛽ Native USDT Gas** | Users pay transaction fees directly in **USDT** via our custom Paymaster. |
| **🔐 Biometric Recovery** | Social recovery combined with secure, hardware-bound biometric signatures. |
| **📱 Institutional UX** | A banking-style interface with **Glassmorphism** for effortless management. |

---

## 🛠️ Technical Architecture & Stack

### 🔹 Protocol Layer
* **ERC-4337 Implementation:** Full Account Abstraction for flexible validation.
* **Smart Contracts:** Solidity `^0.8.19` (OpenZeppelin standards).

### 🔹 Cryptography Layer
* **WebAuthn (P-256):** On-chain verification for biometric hardware signatures.
* **Paymaster Logic:** Abstracted gas management for USDT fee deduction.

### 🔹 Frontend Layer
* **UI Framework:** Tailwind CSS with Glassmorphism effects.
* **Icons:** Lucide-React for a sleek, modern look.

---

## 📁 Repository Layout

```bash
├── 📂 contracts      # Core Smart Wallet logic (IdentAccount.sol)
├── 📂 frontend       # High-fidelity dashboard (Tailwind & Lucide)
├── 📂 docs           # Technical Whitepaper and Architecture
└── 🖼️ IMG_6446.jpg   # Project visual preview
