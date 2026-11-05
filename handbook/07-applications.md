# 7. Applications

`roint-user-dashboard` serves two surfaces from one Next.js 16 app (route groups
`app/(site)` and `app/(app)`), plus the APIs. `proxy.ts` (Next 16's middleware) rewrites
`app.<host>/<section>` to `/app/<section>` for `""`, `nodes`, `add`, `rewards`, `tasks`,
`activity`, `settings`, `verify/<id>`, `transfer/<id>`; everything else is shared.
Redirects: `/join` → `/app/add`, `/profile` → `/app`, `/app/ranks` → `/leaderboard`.

## Public site (no wallet needed)

| Route | |
|---|---|
| `/` | Landing with live summary |
| `/explorer` | Tabs: Overview (live status strip, live 10-min charts, latest uploads and commitments, map, activity, history charts), Uploads (latest 10, live, *View all*), **On-chain** (anchor wallet, proof steps, latest 10 commitments + *View all*, open datasets, reward roots, contracts), Nodes, Samples, Smell events (paged, 25 per page) |
| `/explorer/uploads`, `/explorer/commitments` | Block-explorer lists: totals, filters (quality / node; kind / status), First · ‹ · Page n of m · › · Last, rows per page, all in the URL; page 1 refreshes live |
| `/explorer/uploads/<hash>` | One upload: readings, quality, reward, Merkle proof, batch |
| `/explorer/sessions/<id>` | One sample session: recording chart with phases, every gate check, fingerprint |
| `/explorer/batches/<id>` | One commitment, checked live against the chain; uploads in it |
| `/nodes/<id>` | ROInt Node: name, avatar, blue tick, readings, **run history** (24 h / 7 d / 30 d / all: running for, board on for, uptime, stops, restarts with reasons, timeline, runs table), uploads, events, ownership & on-chain identity; owner tools (rename, verify, transfer, purpose) |
| `/profile/<address>` | Public contributor profile |
| `/leaderboard`, `/ai`, `/docs/<slug>`, `/whitepaper`, `/sticker/<id>` | |

## Contributor app (`/app`, app.roint.network)

Sidebar (bottom tab bar on phones), network chip, notification bell, wallet menu. One live
profile (`/api/wallets/<address>/profile`) feeds every page.

| Route | |
|---|---|
| `/app` | Home: KPIs, earnings, node health, next steps, AI contribution, achievements |
| `/app/nodes` | Fleet summary and node cards (rename, verify, Wi-Fi & firmware) |
| `/app/add` | *New node* (wizard: Hardware → Sensors → Wiring → Connect & test → **Name & claim** (two columns, live preview, 3-step claim checklist, one button) → Go live, ending in a success popup) or *A node I already have* (`#manage`: change Wi-Fi, update firmware, update location over USB). Installing always confirms first: other firmware → "Erase and install"; an existing ROInt Node → *Keep this node* or *Erase and start as a new node* (type ERASE) |
| `/app/samples` | Sample collection: node picker, steps (Blank → Ethanol reference → Your samples), one "can't record right now" reason (offline, firmware, restarting), calibration, sample form (labels the sensors can sense, or *Something else: type a name*), guided live session with Cancel and a 30 s pick-up hint, results, history |
| `/app/rewards` | **tROINT on-chain** card (in wallet, claimable now, next root with countdown, Claim, Add tROINT to wallet), earnings, rank |
| `/app/tasks`, `/app/activity`, `/app/settings` | Smell events to name, history, wallet/data export |
| `/app/verify/<id>`, `/app/transfer/<id>` | Camera verification; accept a node offered to you |

Next steps / notifications are computed from the profile (offline, restart loops, outdated
firmware, suspended, events to name, incoming transfers).

## Public API (selection)

`/api/ingest`, `/api/nodes/{challenge,register,name-check}`, `/api/nodes/<id>` (+
`/identity`, `/verification`, `/transfer`, `/transfer/accept`, `/transfer/cancel`),
`/api/network/{stats,stream,uploads,uploads/<hash>,history,anchors,anchors/<id>,chain,datasets,datasets/<day>}`,
`/api/sessions` (list, start), `/api/sessions/<id>{,/start,/data,/cancel}`, `/api/nodes/<id>/{purpose,uptime}`,
`/api/rewards/claim`, `/api/rewards/epochs[/<n>]`, `/api/network?network=agung` (recent contract events),
`/api/wallets/<address>{,/profile,/export}`, `/api/events`, `/api/leaderboard`, `/api/search`,
`/api/config` (public settings for the browser).

## Admin console (`roint-admin-dashboard`, private, port 3002)

Overview with alerts; Nodes (suspend/resume/revoke/restore, notes); **Verifications**
(photos, approve/reject/remove tick); Contributors (ban, owner-only reward adjustments);
Rewards, AI model, **Chain & anchoring** (Testnet/Mainnet switch with typed confirmation,
chain configs incl. NodeRegistry, token and RewardDistributor addresses, anchor wallet and balance, anchors; turning anchoring off pauses every chain job); Settings
(join, maintenance, announcement); Site content; Team; Audit log. It writes the network
database directly and reads the anchor wallet's status from the public site's
`/api/network/chain`.
