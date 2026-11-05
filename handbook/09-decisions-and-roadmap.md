# 9. Decisions & roadmap

## Key decisions (and why)

| Decision | Why |
|---|---|
| **Raw data off-chain, commitments on-chain** | 8 640 uploads/node/day can't go on a chain cheaply; chains are for trust, not storage; on-chain data is permanent (privacy). Merkle roots + dataset hashes give the same tamper evidence. Same pattern as DIMO, peaq, IoTeX, Helium. |
| **The device is a "ROInt Node", not a "validator"** | Validators produce blocks (Peaq's do); ROInt Nodes provide signed data, a *data node* in the DePIN sense. We kept "node" (already used everywhere, common in DePIN) and define it explicitly instead of renaming (Station / Unit / Machine were considered). Public text says "ROInt Node" on first mention. Network-side software gets other names ("ROInt Verifier"), so "node" always means the device. |
| **Device key instead of MAC** | A MAC can be cloned; a key that never leaves the chip can't. |
| **Server-Sent Events, not WebSockets** | One-way push is all the explorer needs; works inside Next.js route handlers, reconnects automatically, no separate socket server. Swap only if two-way messaging is needed. |
| **DB-polling tailer for the live stream** | Correct across multiple server instances and on a standalone MongoDB (no change streams). |
| **One public leaderboard** | It's public data; the app shows "your rank" instead of a duplicate page. |
| **Contract verifies the chip's P-256 signature (OpenZeppelin P256)** | Peaq has no P-256 precompile; the audited Solidity fallback (~198k gas) means nobody, including ROInt, has to be trusted for node identity; it upgrades automatically if a precompile appears. |
| **Permissionless registry + gas relayer** | Reusing the join flow's two signatures means owners sign nothing new and need no tokens. |
| **Two-signature transfers with a nonce** | No sending to a mistyped address, no taking without consent, no replay. |
| **Rate limit on measurement time; 409 for timestamped too-close uploads** | Lets a backlog flush in seconds while capping a node at real time; a signed timestamp can never become valid, so it must be dropped, not retried (otherwise a quick reboot could block the offline queue forever). |
| **Datasets final after day + 24 h** | Offline nodes can still deliver readings dated into a day; publishing earlier would make the committed hash wrong. |
| **`huge_app` partitions** | 0.3 no longer fits 1.25 MB; huge_app keeps NVS at 0x9000 (key survives) and gives 896 KB for the buffer. We update over USB, so no OTA slots are needed. |
| **Blue tick by human review** | Hardware signatures prove a board; only a person can judge "real sensor, real place". Optional, so it never blocks earning. |
| **Cumulative Merkle claims for tROINT** | One root per day serves every wallet; nothing can be claimed twice; anyone can rebuild the root from the public list. Roots wait 10 min and can be cancelled, one root adds at most 1 000 000 tROINT, totals never decrease, pausable, and the publisher can't mint directly. |
| **Server replies `Connection: close` to nodes** | HTTPClient's keep-alive path crashed nodes before 0.4.1; closing per request costs nothing at one upload per 10 s and protects boards that haven't updated. |
| **Lists page like a block explorer** | Tabs show the latest 10 with *View all*; full lists page on the server with filters in the URL, so they stay fast and shareable as data grows. |
| **Admin console private** | Operations and moderation are the company's; the network, data, firmware, and contracts are open. |

## Next

1. Fund the anchor wallet; deploy NodeRegistry to Agung; re-claim nodes that joined before
   claims were stored.
2. Test firmware 0.3 on a physical board (buffer during a router outage; hotspot from a phone).
3. On-chain tROINT claiming (Merkle-distributed balances or a minter fed by the relayer).
4. Calibration metadata (sensor batch, placement indoor/outdoor) to improve the AI dataset.
5. Community verifiers that re-check signatures and anchors independently.
6. Notifications outside the app (email / Telegram) for offline nodes.
