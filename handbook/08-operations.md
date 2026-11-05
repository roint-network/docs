# 8. Operations

## Run locally

```sh
# MongoDB 7 on 127.0.0.1:27017
cd roint-user-dashboard && npm install && npm run dev        # http://localhost:3000 (app at /app)
cd roint-admin-dashboard && npm install && npm run dev       # http://localhost:3002
cd roint-firmware && pio run                                 # both boards
cd roint-user-dashboard && npm run build:firmware            # rebuild + bundle firmware images
cd roint-contracts && npx hardhat test                       # contract tests
```

A node on your LAN must upload to your machine's LAN address (e.g.
`http://192.168.x.x:3000`), not `localhost`; the join flow fills this in. Web Serial (USB)
and the camera need Chrome/Edge on `https://` or `localhost`.

## Environment

**roint-user-dashboard** (`.env.local`, git-ignored)

| Variable | Purpose |
|---|---|
| `MONGODB_URI`, `MONGODB_NETWORK_DATABASE` | Database (default `roint_network`) |
| `ROINT_PUBLIC_SERVER_URL` | Upload URL suggested to nodes |
| `ROINT_ANCHOR_PRIVATE_KEY` | Dedicated, faucet-funded testnet key: sends commitments, relays the registry |
| `IPFS_API_URL` *or* `PINATA_JWT` (+ `PINATA_API_URL`), `IPFS_GATEWAY` | Optional dataset pinning |
| `INGEST_MIN_GAP_MS` | Test-only override of the 4 s rate limit |

**roint-admin-dashboard** (`.env`): `MONGODB_URI`, `MONGODB_DATABASE` (`roint_admin`),
`MONGODB_NETWORK_DATABASE`, `ADMIN_EMAIL` / `ADMIN_PASSWORD` (bootstrap the first owner
on first start; the password must be changed at first login), `ADMIN_APP_ORIGIN`,
`NEXT_PUBLIC_PUBLIC_SITE_URL`.

**roint-contracts** (`.env`): `PEAQ_DEPLOYER_PRIVATE_KEY`, `PEAQ_AGUNG_RPC_URL`.

## Going live on Agung (checklist)

Done on 2026-10-31:

1. ✓ Funded the anchor wallet (`0xdfAe…4738`) and a separate deployer (`0x91B7…BfAc`).
2. ✓ `cd roint-contracts && npm run deploy:agung` → NodeRegistry, ROIntToken,
   RewardDistributor; addresses set per chain in the network settings.
3. ✓ Queued commitments sent and confirmed; `mq3-raksi-hound` registered on-chain.
4. Open: optional IPFS (Kubo node or `PINATA_JWT`); re-claim nodes that joined before claims
   were stored (`mq135-valley-breath`: Add node → A node I already have → Update location); the
   first reward root publishes when a wallet earns (both local nodes are set to
   *Sample collection*, which earns no upload rewards).

Keys: the deployer key lives only in `roint-contracts/.env` (admin of all three contracts:
pause, cancel a pending root, change limits, revoke nodes). The anchor key in
`roint-user-dashboard/.env.local` sends commitments, relays registrations, and publishes
reward roots. Neither is ever committed.

If chain jobs stop, check admin → Chain & anchoring → *Anchoring enabled* first: it pauses
data proofs, registry relays, and reward publishing together (the audit log shows who
changed it).

## Production

One Google Cloud VM serves `roint.network`, `app.roint.network` (the contributor app),
`admin.roint.network`, and `ci.roint.network` over HTTPS, with MongoDB in Docker, daily backups,
secrets in root-only env files, and automatic rollback on a failed deploy. CI is Woodpecker on the
same server: secret scan (gitleaks), dependency and config scan (Trivy), code scan (Semgrep), tests,
build, and deploy from `main`. Runbook: `roint-user-dashboard/DEPLOY.md`. Keep the admin repository
private.

## Testing practice

- `npm test` (node:test, 63 unit tests in `roint-user-dashboard/tests`; 5 in `roint-sdk`),
  `npx eslint`, `npx tsc --noEmit`, `npm run build` for both apps; `npx hardhat test` (12)
  for contracts. The reward tree is pinned to reference values computed with ethers in both
  the dashboard and the SDK.
- End-to-end checks used during development (kept out of the repos): a production build on
  a spare port with a throwaway database (`MONGODB_NETWORK_DATABASE=roint_e2e_*`,
  dropped afterwards); simulated nodes created with Node's crypto (P-256, DER signatures,
  exactly like the firmware); wallets from viem; a local Hardhat node (chain 31337) in
  place of Peaq, with the real `NodeRegistry` deployed; a stand-in Kubo endpoint returning
  real CIDv1s; headless Chrome with an injected `window.ethereum` that really signs and a
  fake camera feed of the QR sticker. Note: Node's `fetch` drops custom `Host` headers, so
  test host-based routing with curl.
- Each feature was considered done only after its end-to-end run passed and screenshots
  were checked in light, dark, and phone widths.
- Dev server gotchas: don't run `npm run build` in a folder while `next dev` runs there
  (it shares `.next` and caused a reload loop); after stylesheet changes or a reload loop,
  stop the server, delete `.next`, and start it again.
