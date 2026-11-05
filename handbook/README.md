# ROInt.network handbook

**Current as of 2026-10-31.** This is the canonical, up-to-date description of the ROInt
system. Read it before changing code.

ROInt.network (Real-time Olfactory Intelligence Network) is an open network of low-cost electronic
noses: **ROInt Nodes** (ESP32 boards with MQ gas sensors; data devices, not blockchain nodes) sign their readings, a network server checks and
stores them, the Peaq blockchain holds proofs and node identities, and open AI research
learns to recognise smells from the data.

## Read in this order

| # | Document | What it answers |
|---|---|---|
| 1 | [System overview](01-overview.md) | What exists, which repo does what, what's live vs. pending |
| 2 | [Architecture](02-architecture.md) | How a reading travels from the chip to the explorer and the chain |
| 3 | [Node identity & security](03-identity-and-security.md) | Keys, node IDs, every signed message, names, verification, transfers |
| 4 | [Data pipeline](04-data-pipeline.md) | Ingest rules, quality, time, rewards, smell events, live stream |
| 5 | [On-chain layer](05-on-chain.md) | Anchoring, datasets, IPFS, NodeRegistry, the relayer, how to verify |
| 6 | [Firmware](06-firmware.md) | USB protocol, uploads, offline buffer, setup hotspot, partitions |
| 7 | [Applications](07-applications.md) | Public site, explorer, contributor app, admin console, routes and APIs |
| 8 | [Operations](08-operations.md) | Running locally, environment variables, deploying, testing |
| 9 | [Decisions & roadmap](09-decisions-and-roadmap.md) | Why things are the way they are, and what's next |
| 10 | [Glossary](10-glossary.md) | Terms used across code and docs |
| 11 | [Sample collection & validation](11-sample-validation.md) | Node purposes, guided sample sessions, the validation gates, and Phase 2 |
| 12 | [Roadmap: open data, open API, open AI](12-roadmap.md) | Next phases: data growth, the free API gateway and developer portal, SDKs, AI modules, AI Studio, verifier, mainnet |

## Ground rules for contributors (people and AI assistants)

1. **Everything shown is real.** No mock data, no simulated nodes in production paths.
   Tests use separate databases and a local chain.
2. **Signed formats are contracts.** The texts wallets and chips sign, and the data written
   on-chain, are byte-exact (see [03](03-identity-and-security.md) and [05](05-on-chain.md)).
   Changing one breaks verification for every existing node or commitment; add a new
   version (`v2`) instead.
3. **Two copies must stay identical:** `roint-user-dashboard/app/lib/settings.ts` and
   `roint-admin-dashboard/src/lib/settings.ts` (everything below the first two comment lines).
4. **Raw data never goes on-chain;** only hashes, roots, identities, and ownership.
5. **The admin console is private** (proprietary licence). Code is Apache-2.0; documentation and open datasets are CC BY 4.0.
6. **Verify, don't assume:** run the unit tests, lint, and build; for features touching
   devices, chain, or the browser, run an end-to-end check (see [08](08-operations.md)).
