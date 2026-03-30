# 🔐 Confidential Payroll Protocol (CPP)

> **Privacy-native payroll and contractor payout system powered by Fully Homomorphic Encryption — where salaries are settled on-chain, but never exposed.**

[![Built on Fhenix](https://img.shields.io/badge/Built%20on-Fhenix%20CoFHE-6C47FF?style=for-the-badge&logo=ethereum&logoColor=white)](https://fhenix.io)
[![Privara SDK](https://img.shields.io/badge/Privara%20SDK-reineira--os%2Fsdk-00C2A8?style=for-the-badge)](https://reineira.xyz/docs)
[![Sepolia](https://img.shields.io/badge/Testnet-Sepolia-blue?style=for-the-badge&logo=ethereum)](https://sepolia.etherscan.io)
[![Arbitrum Sepolia](https://img.shields.io/badge/Testnet-Arbitrum%20Sepolia-28A0F0?style=for-the-badge&logo=arbitrum&logoColor=white)](https://sepolia.arbiscan.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Fhenix Buildathon](https://img.shields.io/badge/Fhenix-Privacy--by--Design%20Buildathon-6C47FF?style=for-the-badge)](https://fhenix.io)

---

## 🚨 The Problem

On-chain payroll is fundamentally broken for any organization that values privacy or operates under compliance obligations.

| Pain Point | Reality Today |
|---|---|
| 📢 **Salaries are public** | Anyone with a block explorer can see exactly what every contractor earns |
| 🏦 **Institutions can't comply** | Enterprises and regulated entities cannot expose compensation data on a transparent ledger |
| 🏛️ **DAOs have no private primitive** | There is no trustless, on-chain payroll rail that preserves salary confidentiality |
| 🕵️ **Competitive leakage** | Competitor orgs can track your team's pay structure, tenure signals, and hiring velocity |
| 🔒 **No selective disclosure** | Auditors currently see everything or nothing — there's no middle ground |

> Today, if a DAO wants to pay a contributor privately, the only option is a multisig sending stablecoins in the open — exposing amounts, frequency, and counterparty identity to the entire world.

---

## ✅ Our Solution

**Confidential Payroll Protocol (CPP)** is a fully on-chain, privacy-native payroll system that encrypts salary amounts using **Fully Homomorphic Encryption (FHE)** via the Fhenix CoFHE stack. Payments are settled trustlessly — but the amounts remain sealed to everyone except the intended recipient.

- 🔏 Salary amounts are stored as **FHE-encrypted ciphertexts** on-chain
- 👁️ Only the **recipient contractor** can decrypt their own payout using their private key
- ✅ Employers can **cryptographically prove** payments were made — without revealing figures
- 📋 Auditors receive **selective disclosure proofs** scoped to what they're authorized to see
- ⚙️ Stablecoin payment rails are handled by the **Privara SDK**, abstracting the transfer layer

---

## ⚙️ How It Works

### Step-by-Step User Flow

```
Employer                      Smart Contract (FHE)              Contractor
   │                                  │                               │
   │  1. Encrypt salary amount        │                               │
   │  using CoFHE client-side ───────►│                               │
   │                                  │                               │
   │  2. Submit encrypted payload     │                               │
   │  + contractor address ──────────►│                               │
   │                                  │  3. Store euint128            │
   │                                  │  (encrypted amount) on-chain  │
   │                                  │                               │
   │  4. Trigger payout event         │                               │
   │  (Privara SDK handles ──────────►│                               │
   │   stablecoin transfer)           │                               │
   │                                  │  5. Emit PayoutIssued event   │
   │                                  │  (no amount in plaintext) ───►│
   │                                  │                               │
   │                                  │  6. Contractor calls          │
   │                                  │  decrypt() with their key ◄───│
   │                                  │                               │
   │                                  │  7. FHE runtime decrypts      │
   │                                  │  only for keyholder ─────────►│
   │                                  │                               │
   │  8. Employer requests            │                               │
   │  audit proof ───────────────────►│                               │
   │                                  │  9. Selective disclosure      │
   │◄─ ZK-style proof of payment ─────│     proof issued              │
```

1. **Employer registers** an organization and adds contractor wallet addresses
2. **Salary is encrypted** client-side using `useEncrypt` from the CoFHE React hooks library before it ever touches the chain
3. **Encrypted payload** (`euint128`) is submitted to the `ConfidentialPayroll.sol` smart contract via `useWrite`
4. **Privara SDK** handles the stablecoin transfer mechanics on the payment rail layer
5. A `PayoutIssued` event is emitted on-chain — the amount field contains only the ciphertext
6. **Contractor decrypts** their salary record client-side using `useDecrypt`, authorized by their wallet key
7. **Auditor flow** allows scoped, permissioned decryption of specific records via selective disclosure proofs — without exposing the full payroll dataset

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **FHE Runtime** | [Fhenix CoFHE](https://docs.fhenix.io) | Encrypted smart contract execution |
| **Encrypted Types** | `euint128`, `ebool` | On-chain ciphertext storage |
| **Payment Rails** | [Privara SDK](https://reineira.xyz/docs) (`@reineira-os/sdk`) | Stablecoin transfer abstraction |
| **Frontend** | React + CoFHE Hooks | `useEncrypt`, `useDecrypt`, `useWrite` |
| **Smart Contracts** | Solidity + FHE extensions | `ConfidentialPayroll.sol` |
| **Testnets** | Sepolia, Arbitrum Sepolia | Deployment & testing |
| **Wallet** | EIP-1193 compatible (MetaMask, etc.) | Key-based decryption authorization |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CPP Frontend (React)                      │
│                                                                   │
│   ┌──────────────┐   ┌──────────────┐   ┌───────────────────┐   │
│   │ useEncrypt() │   │ useDecrypt() │   │   useWrite()      │   │
│   │ CoFHE Hook   │   │ CoFHE Hook   │   │   CoFHE Hook      │   │
│   └──────┬───────┘   └──────┬───────┘   └────────┬──────────┘   │
└──────────┼─────────────────┼────────────────────┼───────────────┘
           │                 │                     │
           ▼                 ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Fhenix CoFHE Network                          │
│                                                                   │
│   ┌───────────────────────────────────────────────────────────┐ │
│   │              ConfidentialPayroll.sol                       │ │
│   │                                                             │ │
│   │   mapping(address => euint128) private salaries;           │ │
│   │   mapping(address => euint128) private payoutHistory;      │ │
│   │                                                             │ │
│   │   function issuePayout(address contractor,                  │ │
│   │     inEuint128 calldata encryptedAmount) external;          │ │
│   │                                                             │ │
│   │   function getSalary(Permission calldata perm)              │ │
│   │     external view returns (string memory);                  │ │
│   └───────────────────────────────────────────────────────────┘ │
│                              │                                    │
│              FHE Coprocessor (encrypted execution)               │
└──────────────────────────────┼──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Privara SDK Layer                           │
│               (@reineira-os/sdk)                                 │
│                                                                   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  Stablecoin Payment Rail  │  Transfer Abstraction Layer  │   │
│   │  USDC / USDT settlement   │  Multi-network routing       │   │
│   └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
           │                                       │
           ▼                                       ▼
   Sepolia Testnet                      Arbitrum Sepolia Testnet
```

### Key Smart Contract Properties

- **`salaries`** — `mapping(address => euint128)` — FHE-encrypted salary records per contractor
- **`issuePayout()`** — Accepts encrypted amount as `inEuint128`, stores ciphertext, triggers Privara payment rail
- **`getSalary()`** — Permissioned view function; decrypts only for the calling wallet's authorized key
- **`getAuditProof()`** — Issues selective disclosure proof for a specified address range without full plaintext exposure

---



## 🔗 Links

| Resource | URL |
|---|---|
| 📘 Fhenix Documentation | [docs.fhenix.io](https://docs.fhenix.io) |
| 🔧 Privara SDK Docs | [reineira.xyz/docs](https://reineira.xyz/docs) |
| 🌐 Live Demo | _Coming soon_ |
| 📄 Smart Contract (Sepolia) | _Deploy address — coming soon_ |
| 📄 Smart Contract (Arbitrum Sepolia) | _Deploy address — coming soon_ |
| 🐦 Twitter / X | _Coming soon_ |

---

## 👥 Team

Built for the **Fhenix Privacy-by-Design dApp Buildathon**.

> _Confidential Payroll Protocol — because what you earn is between you and your employer, not the entire blockchain._

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
