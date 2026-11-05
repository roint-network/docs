# 4. Data pipeline

## Ingest (`POST /api/ingest`)

Checks run in this order; each failure returns a status the firmware understands
(4xx other than 429 = permanent, drop it; 429/5xx/network error = retry later):

| Check | Failure |
|---|---|
| `X-ROInt-Signature` present, hex, ≤ 144 chars | 401 |
| Body ≤ 4 KB, valid fields (`node_id`, `boot_id`, `seq`, `uptime_ms`, `firmware`, 1–4 `readings`, optional `rssi`, `reset_reason`, `measured_at`) | 400 |
| Network in maintenance (`ingestEnabled` off) | 503 |
| Node exists / not revoked | 404 / 403 |
| Signature matches the node's key | 401 |
| `(boot_id, seq)` not a replay | 409 |
| `measured_at` within [now − 24 h, now + 2 min] | 422 |
| ≥ 4 s after the node's previous **measurement** | 409 if the upload carries `measured_at` (it can never become valid), else 429 |
| Body hash never seen before | 409 |

## Time

`measured_at` (Unix ms, firmware 0.3, from NTP) is the reading's time when present;
otherwise arrival time. `readings.ts`, `uploads.ts`, rewards day, air baseline, and events
use the measured time. `nodes.lastSeenAt` is arrival (drives "online", 2-minute window);
`nodes.lastMeasuredAt` is the latest measurement. Buffered uploads are marked in activity.

## Quality flags (per reading)

| Flag | Rule (defaults; operators can change some) |
|---|---|
| `warming` | uptime < `warmupSeconds` (60 s) |
| `saturated` | raw ≥ 4090 |
| `dead` | raw ≤ 5 |
| `flatline` | the same value `flatlineRun` (30) uploads in a row |
| `outdated` | firmware older than `minFirmware` (all readings of the upload) |
| `ok` | none of the above |

An upload is **valid** only if every reading is `ok`.

## Node purpose

Environment, samples, or both (see [11](11-sample-validation.md)). Samples-only nodes don't
earn environment rewards. The ingest reply to a live upload may carry a waiting sample
session.

## Rewards (test, off-chain)

`rewardPerUpload` micro-tROINT (default 10 000 = 0.01 tROINT) per valid upload, up to
`dailyCapPerNode` (default 50 tROINT) per node per UTC day. Nothing is earned when rewards
are disabled, the node is suspended, or the wallet is banned. Balances: `wallets`,
`reward_days`, `nodes.rewardUnits`. Tiers by total: Sniffer 0, Scout 10, Tracker 100,
Nose 1 000, Master Nose 10 000. On-chain claiming is not built yet.

## Air signal and smell events

Each channel keeps a slow EMA baseline (α = 0.01) of valid readings. ratio = value /
baseline; the air score (0–100) is derived from it. An event opens at ratio ≥ 1.3 and
closes below 1.12; closed events get features and a prediction from the community kNN
model once a class has ≥ `aiMinExamples` (5) owner labels.

## Live stream

One tailer per server process polls MongoDB every 1.5 s (and immediately after an upload
on that process) and pushes `upload`, `activity`, and `anchor` events to every open
`GET /api/network/stream` (Server-Sent Events, `?node=<id>` to filter, keep-alive every
15 s). Polling the database rather than an in-memory bus keeps it correct across several
server instances and on a standalone MongoDB.

## Operator settings (`settings` collection, admin console)

`network` (testnet/mainnet), per-chain `chainId`, `name`, `rpcUrl`, `explorerUrl`,
`faucetUrl`, `currency`, `registryAddress`; `joinOpen`, `ingestEnabled`, `rewardsEnabled`,
`rewardPerUpload`, `dailyCapPerNode`, `warmupSeconds`, `flatlineRun`, `minFirmware`,
`anchoringEnabled`, `anchorIntervalMinutes`, `aiMinExamples`, `announcement`.
`normalizeSettings` fills anything missing or invalid with defaults.
