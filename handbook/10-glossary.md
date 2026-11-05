# 10. Glossary

| Term | Meaning |
|---|---|
| **ROInt Node** (node) | A physical sensor device (ESP32 + sensors) that measures the environment and signs every reading with its chip-generated P-256 key. A data node, **not** a blockchain node: it doesn't store or validate the chain. See [1. Overview](01-overview.md#what-a-roint-node-is-and-isnt) |
| **Blockchain node / validator** | A computer running Peaq itself. Peaq operates these; ROInt Nodes are not validators |
| **ROInt Verifier** | Reserved name for future community software that re-checks data and proofs independently |
| **Node purpose** | What a node is used for: environment monitoring, sample collection, or both |
| **Run / stop / restart** | Node run history: a run is continuous uploads; a stop is a gap of 3+ missed uploads; a restart is a new boot ID (power or crash), while the same boot ID after a gap means only the connection was down |
| **Node ID** | First 8 bytes of SHA-256 of the node's uncompressed public key (16 hex) |
| **Claim** | The join's two signatures: chip over the challenge, wallet over the ownership text |
| **Upload** | One signed JSON body from a node (1–2 readings); its SHA-256 is the upload hash |
| **Reading** | One sensor value: raw ADC (0–4095) and pin millivolts, with a quality flag |
| **Valid upload** | Every reading flagged `ok`; earns tROINT |
| **tROINT** | Test reward unit tracked off-chain (1 tROINT = 1 000 000 units) |
| **Air score / ratio** | Reading relative to the node's own slow baseline; 100 = normal |
| **Smell event** | A sustained rise (≥ 1.3× baseline until < 1.12×) on a channel |
| **Commitment / anchor** | A 0-value Peaq transaction carrying a Merkle root or a dataset hash |
| **Merkle root / proof** | One hash for a batch of uploads; a proof shows one upload is in it |
| **Open dataset** | One finished UTC day of readings as a CSV, hashed on-chain, optionally on IPFS |
| **CID** | IPFS content address of a file |
| **Anchor wallet** | The server's dedicated key that sends commitments and pays relay gas |
| **RewardDistributor** | Contract holding the daily reward root; owners claim tROINT with a Merkle proof of their cumulative total |
| **Reward root (epoch)** | One Merkle root over every wallet's total earned tROINT, published daily; claimable after a 10-minute delay |
| **NodeRegistry** | Contract holding node keys and owners; verifies both claim signatures |
| **Relayer** | The server submitting signed claims/transfers to NodeRegistry |
| **Blue tick / verified** | Node approved after camera verification by an operator |
| **Offline buffer** | Firmware 0.3 storage of signed readings while uploads can't get through |
| **Setup hotspot** | Firmware 0.3's `ROInt-xxxxxx` Wi-Fi with a captive page to change Wi-Fi |
| **measured_at** | Unix ms when readings were taken (NTP), sent by firmware 0.3 |
| **Contributor app** | `/app` / app.roint.network: the wallet-based dashboard for owners |
| **Admin console** | Private operators' app (`roint-admin-dashboard`) |
