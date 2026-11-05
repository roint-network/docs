# 3. Node identity & security

## The device key

- On first boot the firmware generates a **P-256 (secp256r1)** key with the hardware RNG
  (mbedtls) and stores the 32-byte private key in NVS (`roint-node` namespace, key `key`,
  partition at `0x9000`). It is never sent anywhere.
- **Node ID** = first 8 bytes of `SHA-256(0x04 ‖ x ‖ y)` (uncompressed public key), as 16
  lowercase hex characters. The server, the SDK, and `NodeRegistry.nodeIdOf` all recompute it.
- The key survives reboots, power cuts, and firmware **updates** (the web installer updates
  with `eraseAll: false`). Only a full erase (first install over other firmware) creates a
  new key, i.e. a new node.
- We use a key rather than the MAC address because a MAC can be copied; a key that never
  leaves the chip can't.

## Every signed message (byte-exact)

Wallet messages are signed with `personal_sign` (EIP-191). Device signatures are DER ECDSA
over SHA-256 of the exact bytes. `\n` is a newline; hex is lowercase, no `0x` unless shown.

| Purpose | Signer | Exact text / bytes |
|---|---|---|
| Upload | chip | the raw JSON body; header `X-ROInt-Signature: <DER hex>` |
| Hardware challenge (join) | chip | `roint-node-challenge:<64-hex challenge>` |
| Claim ownership (join) | wallet | `ROInt.network node ownership\nNode: <nodeId>\nChallenge: <challenge>` |
| Label a smell event | wallet | `ROInt.network smell label\nEvent: <eventId>\nLabel: <label>` |
| Name / avatar | wallet | `ROInt.network node identity\nNode: <nodeId>\nName: <name or (automatic)>\nAvatar: <avatar>\nIssued: <ISO time>` |
| Camera verification | wallet | `ROInt.network node verification\nNode: <nodeId>\nDevice photo: <sha256>\nPlacement photo: <sha256>\nIssued: <ISO time>` |
| Offer a node | owner wallet | `ROInt.network node transfer\nNode: <nodeId>\nFrom: <0x owner>\nTo: <0x recipient>\nNonce: <n>` |
| Accept a node | recipient wallet | `ROInt.network node transfer acceptance\n` + the same four lines |
| Cancel an offer | owner wallet | `ROInt.network node transfer cancel\nNode: <nodeId>\nNonce: <n>` |

Sources: `roint-user-dashboard/app/lib/ownership.ts`, `node-identity.ts`, `verification.ts`,
and `roint-contracts/contracts/NodeRegistry.sol` (which rebuilds the ownership and transfer
texts on-chain). Messages with `Issued:` are accepted within ±10 minutes.

## Joining (claim)

1. Browser → `POST /api/nodes/challenge` → a single-use 32-byte challenge (expires).
2. Browser asks the board over USB to sign it; the wallet signs the ownership text.
3. `POST /api/nodes/register` checks: node ID matches the public key; the chip signature;
   the wallet signature; challenge unused; not owned by another wallet (409); joining
   open; wallet not banned. Sensors: 1–2, each type once, each on its own pin.
4. The **claim** (challenge + both signatures) is stored on the node, so it can be relayed to
   `NodeRegistry` later. Re-claiming with the same wallet updates location and claim; it
   never creates a duplicate.

## Names and avatars

- Chosen names: 3–24 chars, `[a-z0-9-]`, start with a letter, no trailing or double hyphen,
  unique network-wide (unique index on `nameLower`), reserved words refused.
- Automatic names: `<adjective>-<noun>-<last 4 hex of node ID>`. Chosen names may not end in
  `-` + 4 hex, so the two can never collide.
- 12 standard avatars (`app/lib/node-identity.ts`); automatic one derived from the node ID.

## Camera verification (blue tick, optional)

Owner scans the node's QR sticker (`/sticker/<id>`, encodes `<origin>/nodes/<id>`), takes two
**live** camera photos (device + placement), signs the verification text. The server checks
the QR belongs to the node, JPEG magic bytes, two different photos (≤ 1.5 MB each), the
signature window, one pending request at a time. Photos are stored in `verifications` and
served **only** to signed-in admins. An operator approves (sets `verifiedAt`) or rejects
with a note the owner sees; owner/admin can remove a tick. All decisions are audited.

## Transfers

Two signatures are always required. The owner's offer is valid for 7 days for the node's
current `transferNonce`; the recipient's acceptance moves ownership atomically (only if the
owner and nonce are unchanged), increments the nonce, appends to `ownerHistory`, and queues
the same two signatures for `NodeRegistry.transferNode`. Earned rewards stay with the
previous owner. Suspended nodes can't be transferred; banned wallets can't receive.

## Other protections

- Upload replay: every signed body is accepted once (`uploads._id` = its SHA-256) and
  `(boot_id, seq)` must increase within a boot.
- Rate: one upload per 4 s of **measurement** time per node.
- Admin mutations: same-origin check, session auth, forced first-password change, role
  permissions (owner/admin/reviewer/editor), zod schemas, audit log.
- Secrets live in `.env.local` (git-ignored). The anchor key is a dedicated testnet key.
