# 2. Architecture

```
 ESP32 node (roint-firmware)
   key generated on chip (P-256), never leaves it
   signs every upload body  ──HTTP POST /api/ingest + X-ROInt-Signature──┐
   offline: signs + stores in flash, sends backlog later                  │
                                                                          ▼
 Network server (roint-user-dashboard, Next.js 16, MongoDB "roint_network")
   ingest: verify signature → replay/rate checks → quality → air/events → reward
   live tailer ──Server-Sent Events /api/network/stream──► explorer, app, node pages
   anchor engine (runs after uploads, under a DB lock):
     seal uploads → Merkle root ┐
     seal finished day → CSV hash (+ IPFS CID) ┼─► send 0-value tx from anchor wallet ─► Peaq
     relay join/transfer signatures ───────────┘   confirm receipts (block, time)
                                                                          │
 Peaq (Agung testnet, chain 9990)                                         ▼
   anchor txs:  data = ROINT-ANCHOR:v1:<root> / ROINT-DATASET:v1|v2:…
   NodeRegistry contract: verifies chip P-256 + owner signatures itself

 Admin console (roint-admin-dashboard, private) ──writes── settings, moderation,
   verification reviews (same MongoDB, plus "roint_admin" for staff/audit)
```

## Trust boundaries

- **The chip** is trusted to keep its key secret. A valid signature proves a reading came
  unchanged from the board holding that key. It does **not** prove the value is correct
  (custom firmware can sign invented numbers): quality flags, per-node baselines,
  verification, and review address that.
- **The server** is not trusted for history: Merkle anchoring makes past uploads
  tamper-evident, daily dataset hashes make whole days checkable, and NodeRegistry checks
  identities without the server.
- **Wallets** prove ownership. The site only ever asks for public addresses and
  `personal_sign` signatures; never keys or seed phrases.

## Storage

| Collection (`roint_network`) | Holds |
|---|---|
| `nodes` | Identity (public key, owner, name, avatar), sensors, location (city, ~0.1°), health, rewards, `claim` signatures, `onChain` registry state, `verification`, `transferNonce`, `ownerHistory` |
| `readings` | One row per sensor reading: `ts` (measurement time), raw ADC, mV, quality flag, `uploadHash`, `anchorId` |
| `uploads` | One row per accepted signed body (`_id` = SHA-256 of the bytes): replay protection + summary for the live stream |
| `anchors` | Commitments: upload batches (`kind: uploads`) and daily datasets (`kind: dataset`), status, tx, block |
| `datasets` | One per published UTC day: SHA-256, rows, bytes, CID |
| `wallets`, `reward_days` | Reward balances and per-node per-day accounting |
| `events` | Smell events with features, AI prediction, owner label |
| `verifications` | Camera verification requests with photos (private) |
| `transfers` | Ownership offers/acceptances and their on-chain state |
| `activity` | Public activity feed (7-day TTL) |
| `settings` (`_id: "network"`) | Operator settings, read by the server with a 5 s cache |
| `meta` | Anchor engine lock and timers |
