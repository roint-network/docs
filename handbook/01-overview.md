# 1. System overview

## The three layers

| Layer | What it does | Where |
|---|---|---|
| **IoT** | **ROInt Nodes** (ESP32 + MQ-135 / MQ-3) measure air, sign every reading with a key created on the chip | `roint-firmware` |
| **Network** | Verifies signatures, checks quality, stores readings, computes rewards and smell events, streams everything live, relays proofs to the chain | `roint-user-dashboard` (Next.js + MongoDB) |
| **Blockchain** | Merkle roots of uploads, hashes of daily open datasets, and node identities/ownership on Peaq | `roint-contracts`, Peaq Agung testnet (chain 9990) |
| **AI** | Detects smell events against each node's own baseline; owners label them; an open kNN model learns from labels | inside `roint-user-dashboard` |

## What a ROInt Node is (and isn't)

**A ROInt Node is a physical sensor device**: an ESP32 with its sensors (today MQ-135 / MQ-3,
later noise and other modules) placed somewhere to measure the environment or record samples.
It has its own identity: a P-256 key generated on the chip that never leaves it, from which
its node ID is derived. Every reading it sends is signed with that key, and it belongs to the
wallet that claimed it.

In blockchain, "node" usually means a computer that runs a chain. **A ROInt Node does not.**
It's a *data node* in the DePIN sense (a contributor of real-world data), not a blockchain node.

| A ROInt Node… | A ROInt Node does not… |
|---|---|
| measures air (and later noise) and signs every reading | store the blockchain or a copy of the ledger |
| proves it's a real, unique board by its chip key | produce or validate blocks, or vote on consensus |
| uploads to the ROInt network, which checks and stores the data | hold funds or sign transactions on the chain |
| is registered on Peaq (`NodeRegistry`) with its key and owner | need tokens, gas, or a wallet of its own |
| earns test rewards (tROINT) for its owner's wallet | trust anyone else's data: its signature covers only its own readings |

Who does what:

| Role | Who | In this project |
|---|---|---|
| **ROInt Node** | Contributors' devices | Measure and sign data |
| **ROInt network server** | `roint-user-dashboard` | Verifies signatures, checks quality, stores data, computes rewards, seals Merkle roots, relays registrations |
| **Peaq nodes / validators** | Peaq's own infrastructure | Run the chain that holds our commitments and the registry |
| **Owner** | A wallet | Claims nodes, signs changes (name, purpose, transfers), receives rewards |
| **ROInt Verifier** (reserved) | Future community software | Independently re-checks data and proofs. Never called "node" |

Always write **ROInt Node** on first mention in public text (site, docs, posts); "node" alone is
fine after that. Don't call a ROInt Node a validator, miner, or full node.

## Repositories (GitHub org `roint-network`)

| Repo | Licence | Contents |
|---|---|---|
| `roint-user-dashboard` | Apache-2.0 | Public site, live explorer, contributor app (`/app`, app.roint.network), network server and all public APIs |
| `roint-admin-dashboard` | **Proprietary, private** | Operators' console: settings, moderation, verifications review, chain, team, audit |
| `roint-firmware` | Apache-2.0 | ESP32 / ESP32-S3 node firmware (PlatformIO) |
| `roint-contracts` | Apache-2.0 | `NodeRegistry.sol` (node identity + transfers), `ROIntToken.sol` (tROINT), `RewardDistributor.sol` (cumulative Merkle claims); deployed on Agung |
| `roint-sdk` | Apache-2.0 | TypeScript SDK, on npm as [`@roint/sdk`](https://www.npmjs.com/package/@roint/sdk): API client, signature verification, Peaq helpers |
| `roint-network-core`, `roint-network-node` | Apache-2.0 | Reserved / early. Network-side software built here gets its own public name (for example *ROInt Verifier*), so "node" always means the sensor device |
| `hardware-design-files` | MIT (CERN-OHL planned) | Hardware designs (placeholder until the first board files) |
| `roint-sdk-python` | Apache-2.0 | Python SDK, on PyPI as [`roint`](https://pypi.org/project/roint/), for the Open API |
| `docs` | CC BY 4.0 | This handbook, research plan, and protocols |
| `.github` | Apache-2.0 | Org profile, contributing, security policy |

## Status (2026-10-31)

| Capability | Status |
|---|---|
| Join a real ESP32 from the browser (flash, wire check, hardware + wallet claim, Wi-Fi) | **Live**, tested with the founder's board |
| Signed uploads, quality flags, rewards (tROINT, off-chain), tiers, leaderboard | **Live** |
| Live explorer over Server-Sent Events, history charts, Merkle proofs per upload | **Live** |
| Contributor app, multiple nodes, names/avatars, notifications, CSV export | **Live** |
| Camera verification (blue tick) with operator review | **Live** |
| Anchoring to Peaq | **Live on Agung** since 2026-10-31: every batch root and dataset hash is a confirmed transaction from `0xdfAeC4F07E5d89612464d74Babf88ddE216D4738` |
| Daily open datasets (CSV + on-chain hash) | **Live**, hashes confirmed on Agung (first: 2026-10-30) |
| IPFS pinning of datasets | **Built and tested** with a stand-in node; needs `IPFS_API_URL` or `PINATA_JWT` |
| NodeRegistry (on-chain identity, chip signature verified by the contract) + transfers | **Live on Agung** `0x90C38b1B6E66509A0236397E8410A25A738086a1`; `mq3-raksi-hound` registered |
| tROINT claims (ROIntToken + RewardDistributor, daily Merkle roots) | **Live on Agung**: token `0xCe757B064F383A91d6edAaf1c8B62F96A29e9121`, distributor `0x8fFdb08474c084B65f5ecFA38f6a7E96DfC051BE`; the first root publishes once a wallet has earned |
| Firmware 0.4.1 (offline buffer, setup hotspot, sample sessions, crash fix) | **Bundled and current.** 0.4.0 installed on a real board (`mq3-raksi-hound`) and found to crash after each upload (use-after-free in the HTTP client); fixed in 0.4.1, and the server sends `Connection: close`, which already stopped the crash on 0.2 (`mq135-valley-breath`). 0.4.1 on hardware is the next check |
| Two ways to take part (environment / samples / both), guided sample sessions, Gates 1–3, blank + ethanol calibration, custom sample names, cancel | **Live** (server, app, explorer), simulated end-to-end; first real session waits for a steady node on 0.4.1 |
| Run history per node (runs, stops, restarts with reasons; restart vs Wi-Fi outage) | **Live** |
| Explorer paging (latest 10 + View all; `/explorer/uploads`, `/explorer/commitments`) | **Live** |
| Label evidence and track record (Gates 4–5), on-chain session commitments | Phase 2 |
