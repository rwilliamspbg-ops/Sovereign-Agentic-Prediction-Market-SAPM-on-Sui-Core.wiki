# Sovereign Agentic Prediction Market (SAPM) Wiki

Welcome to the official technical documentation for the **Sovereign Agentic Prediction Market (SAPM)** built natively on Sui Core. This system integrates high-performance decentralized infrastructure with autonomous agentic decision-making, optimizing for ultra-low latency, cryptographic certainty, and resource-efficient execution.

## 📖 Table of Contents
* [1. Architecture Overview](#1-architecture-overview)
* [2. Move Smart Contracts (Sui Core)](#2-move-smart-contracts-sui-core)
* [3. Protocol Integration & Kernel Bypass](#3-protocol-integration--kernel-bypass)
* [4. Post-Quantum Cryptography & Security](#4-post-quantum-cryptography--security)
* [5. Formal Verification & Mathematical Proofs](#5-formal-verification--mathematical-proofs)
* [6. Green AI & Compute Sustainability](#6-green-ai--compute-sustainability)

---

## 1. Architecture Overview
SAPM shifts the traditional prediction market paradigm by substituting human oracle delays with autonomous agent networks capable of real-time predictive computation. 

### Key Design Pillars:
* **Asynchronous Consensus:** Leveraging Sui’s object-centric data model to process independent market events in parallel without global lock contention.
* **Agentic Offloading:** Offloading heavy inference and predictive calculations to specialized decentralized nodes, minimizing on-chain execution costs.
* **Deterministic Settlement:** Using programmable transaction blocks (PTBs) to pipe machine-verifiable oracle feeds directly into market resolution pools.

---

## 2. Move Smart Contracts (Sui Core)
The core market mechanics are implemented in Sui Move, ensuring asset safety, data isolation, and strict object ownership.

### Core Modules:
* `market.move`: Handles market creation, liquidity provisioning, share minting, and dynamic automated market maker (AMM) bonding curves.
* `agent_registry.move`: Manages agent stake, reputation metrics, and cryptographic public keys authorized for oracle settlement.
* `resolution.move`: Governs dispute periods, cryptographic proof validations, and automated payout execution.

> 💡 **Tip:** Utilize Sui's multi-resolution PTBs to batch market discovery, agent evaluation, and settlement into a single atomic execution block.

---

## 3. Protocol Integration & Kernel Bypass
To support high-throughput agent-to-node telemetry and sub-millisecond data distribution, the off-chain network implements advanced low-overhead communication layers.

* **Zero-Copy Data Paths:** Utilizing Linux kernel-bypass architectures via `AF_XDP` sockets to ingest real-time external data streams without overhead.
* **High-Performance Runtimes:** Memory-safe execution built in Rust to maximize packet throughput (2.4–2.5 Mpps per processing core target).
* **Adaptive Workload Routing:** Systematically distributing predictive weight metrics across heterogeneous mobile and edge nodes to prevent network bottlenecks.

---

## 4. Post-Quantum Cryptography & Security
Securing long-tail prediction markets against emergent computational threats requires hardened, future-proof cryptographic primitives.

* **Hybrid Key Exchange:** All off-chain transport security and multi-agent consensus coordination lines rely on hybrid key exchange mechanisms combining standard elliptic curves with post-quantum algorithms (e.g., `x25519-mlkem768`).
* **Stateful Signatures:** On-chain transition states and off-chain oracle assertions are guarded by post-quantum resistant signatures to guarantee historical immutability.

---

## 5. Formal Verification & Mathematical Proofs
To guarantee protocol correctness and eliminate edge-case vulnerabilities in complex market state transitions, foundational invariants are formally proven.

* **Machine-Checked Invariants:** Implementation of formal mathematical proofs utilizing the **Lean 4** proof assistant.
* **Traceability Matrix:** Every core on-chain state transition maps explicitly back to a validated Lean 4 theorem, ensuring code behavior mirrors mathematical specifications perfectly.

---

## 6. Green AI & Compute Sustainability
SAPM is committed to minimizing the ecological footprint of decentralized predictive AI training and continuous market inference.

* **Decentralized Cooling Alignment:** Node distribution topologies prioritize clusters running on green grids or utilizing localized, resource-efficient cooling mechanisms.
* **Sustained Efficiency:** Utilizing hyper-optimized communication protocols dramatically reduces unnecessary compute cycles during massive multi-node training and inference sessions, significantly lowering water and capital consumption overhead.

---

### 🛠️ Getting Started
To begin contributing to the codebase, check out the `SAPM on Sui Core Wiki` subpages or dive straight into the deployment guides in the `/move` directory of the repository.