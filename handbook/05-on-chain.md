# 5. On-chain layer (Peaq)

Chain settings are per network mode (testnet: Peaq Agung, chain 9990, RPC
`https://wss-async-agung.peaq.xyz`, explorer `https://agung-testnet.subscan.io`; mainnet:
Peaq, chain 3338). Operators switch mode and edit chains in the admin console.

## The anchor wallet

`ROINT_ANCHOR_PRIVATE_KEY` (in `roint-user-dashboard/.env.local`, git-ignored) is a
dedicated testnet key. It sends every commitment and relays registry calls, so users
never need tokens. Local install: `0xdfAeC4F07E5d89612464d74Babf88ddE216D4738`, funded and <!-- gitleaks:allow (public address) -->
sending since 2026-10-31. It also holds `PUBLISHER_ROLE` on the RewardDistributor. Without a key or with < 0.001 of the native token, everything is sealed
and **queued**; nothing is skipped and no retries are used up.

## The anchor engine (`app/lib/anchor.ts`)

Runs after uploads (and on admin "seal now"), under a lock in `meta`:

1. **Seal uploads** every `anchorIntervalMinutes` (10): hashes of all un-anchored uploads
   (oldest first, ≤ 5 000) → Merkle root (SHA-256 pairs, last node duplicated on odd
   levels, leaves in (first time, hash) order). Readings get `anchorId`.
2. **Seal a dataset**: the oldest finished UTC day older than now − 24 h (the backfill
   window) with no dataset yet → canonical CSV → SHA-256.
3. **Send** (at most every 20 s, ≤ 3 per run, oldest first): pin datasets to IPFS first if
   configured, then a 0-value transaction to the anchor wallet's own address with data:
   - `ROINT-ANCHOR:v1:<merkle root>`
   - `ROINT-DATASET:v1:<YYYY-MM-DD>:<sha256>`
   - `ROINT-DATASET:v2:<YYYY-MM-DD>:<sha256>:<cid>` (when pinned)
4. **Confirm**: receipt → `status: confirmed`, block number, block time; reverted → retry.
5. **Relay the registry** (when the chain has `registryAddress`).

Statuses: `awaiting-key` / `failed` (queued) → `submitted` → `confirmed`. Funding and
connectivity errors don't count as attempts; other failures stop after 8.

## Open datasets

`GET /api/network/datasets/<day>` streams the day's CSV, byte-identical to what was hashed
(header `X-ROInt-SHA256`). Columns:
`timestamp_utc,node_id,sensor,gpio,adc_raw,adc_pin_mv,quality,upload_hash`, rows ordered by
(time, upload hash, GPIO), `\n`-terminated. Days are final 24 h after they end, because
offline nodes may still deliver readings dated into them.

**IPFS:** set `IPFS_API_URL` (your own Kubo node, `/api/v0/add?cid-version=1&pin=true`) or
`PINATA_JWT`. The file is rebuilt, its hash re-checked, pinned, and the CID stored and
committed (v2). `IPFS_GATEWAY` sets link targets (default `https://ipfs.io`).

## NodeRegistry (`roint-contracts/contracts/NodeRegistry.sol`)

- `registerNode(nodeId, qx, qy, challenge, r, s, owner, ownerSignature)`: checks
  `nodeIdOf(qx,qy) == nodeId`; verifies the **chip's P-256 signature** over
  `sha256("roint-node-challenge:" + hex(challenge))` with OpenZeppelin `P256.verify`
  (precompile if the chain has one, pure Solidity otherwise; Peaq has none today, ~198k
  gas); verifies the owner's `personal_sign` over the ownership text; challenge single-use.
  Permissionless: anyone may submit. `s` must be low (the relayer normalises DER signatures).
- `transferNode(nodeId, to, ownerSignature, recipientSignature)`: both signatures for the
  current nonce; increments the nonce.
- `setRevoked(nodeId, bool)`: `OPERATOR_ROLE` only; blocks transfers; can't move ownership.
- Deploy: `npm run deploy:agung` deploys NodeRegistry, ROIntToken and RewardDistributor
  together (needs `PEAQ_DEPLOYER_PRIVATE_KEY` with AGUNG); then set the addresses in admin →
  Chain & anchoring. Done for Agung on 2026-10-31 (see below).

The relayer (`app/lib/registry-relay.ts`) registers nodes that have a stored claim, then
transfers in nonce order; it reads the contract first to avoid duplicates and records
`nodes.onChain` / `transfers.onChain`. Nodes that joined before claims were stored (e.g.
`mq135-valley-breath`) need one re-claim (App → Add node → *A node I already have* → *Update
location*).

## Deployed contracts (Agung, chain 9990)

| Contract | Address | Admin |
|---|---|---|
| NodeRegistry | `0x90C38b1B6E66509A0236397E8410A25A738086a1` | deployer `0x91B734585b6d819b772EC251041de8880698BfAc` |
| ROIntToken (tROINT) | `0xCe757B064F383A91d6edAaf1c8B62F96A29e9121` | deployer; `MINTER_ROLE` = distributor only |
| RewardDistributor | `0x8fFdb08474c084B65f5ecFA38f6a7E96DfC051BE` | deployer (pause, cancel, limits); publisher = anchor wallet |

Transactions and parameters: `roint-contracts/deployments/9990.json`. The addresses live in
the network settings per chain (`registryAddress`, `tokenAddress`, `distributorAddress`),
editable in the admin console. The deployer key is only in `roint-contracts/.env`
(git-ignored) and is needed again only to change limits or redeploy.

## tROINT claims (`app/lib/reward-publish.ts`, `RewardDistributor.sol`)

1. Valid uploads add micro-tROINT to `wallets.rewardUnits` (off-chain ledger; 1 tROINT =
   1 000 000 units = 10^18 wei, so wei = units × 10^12).
2. Once per `REWARD_EPOCH_MS` (24 h; env override for tests) the chain loop builds a tree of
   `(wallet, cumulative wei)` and calls `publish(number, root, total, dataHash)` after a free
   `simulateContract`. Totals never decrease; a banned wallet keeps its previous total. A root
   identical to the last one isn't republished. Stored in `reward_epochs`.
3. The root becomes claimable `delay` (600 s) after its block. The app's Rewards page calls
   `/api/rewards/claim`, which reads the **active root from the chain**, finds the stored list
   with that root, and returns the proof; the owner's wallet sends `claim(account, cumulative,
   proof)` and receives `cumulative − claimed[account]`.
4. Every list is public: `/api/rewards/epochs/<n>` (JSON) and `?format=csv` (the exact bytes
   behind `dataHash`).

Leaves: `keccak256(bytes.concat(keccak256(abi.encode(account, cumulative))))`, sorted-pair
hashing (OpenZeppelin `StandardMerkleTree`); `tests/reward-tree.test.ts` pins reference values
computed with ethers, and the contract tests cover double claims, wrong accounts/amounts,
the delay, cancellation, `maxIncrease`, pause, and the cap.

A leaked publisher key can at most publish one root adding ≤ `maxIncrease` (1 000 000 tROINT),
which waits 10 minutes and can be cancelled by the admin (`cancelPending`) or blocked with
`pause`; it can never mint directly.

## Verifying anything yourself

- Upload → its page shows the Merkle path; `verifyProof(leaf, proof, root)`.
- Commitment → `/explorer/batches/<id>` checks the transaction live; or:
  `eth_getTransactionByHash` on any RPC, hex-decode `input`, compare.
- Dataset → download, `sha256sum`, compare with the transaction (and the CID via IPFS).
- Node → `NodeRegistry.getNode(nodeId)` returns key, owner, nonce, revoked.
- Rewards → download `/api/rewards/epochs/<n>?format=csv`, check `sha256` = the root's
  `dataHash`, rebuild the tree, compare with `RewardDistributor.activeEpoch().root`.
