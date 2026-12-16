# 12. Roadmap: open data, open API, open AI

Written 2026-10-31. The goal for the next phase: **anyone can use ROInt's data and AI
modules through a free, documented API, the way developers use OpenAI or Gemini, except
everything is open source: the data, the models, the code, and the proofs.** Operators build
and publish AI modules from the admin console; users and developers consume them.

## Where we stand (facts, 2026-10-31)

| Area | State |
|---|---|
| Data | ~2 900 signed uploads from 2 nodes, 1 daily dataset, **0 smell events, 0 labels, 1 sample session** |
| AI | One module: k-nearest-neighbour smell naming on owner-labelled events (`app/lib/knn.ts`); nothing to train on yet |
| API | Public JSON routes (`/api/network/*`, `/api/nodes/*`, `/api/rewards/*` …), unversioned, no keys, no rate limits, no OpenAPI spec |
| SDK | TypeScript `@roint/sdk` 0.3.0 (API client, signature checks, reward-tree verification, claims); no Python |
| Chain | Live on Agung: data proofs, NodeRegistry, tROINT claims |
| Hardware | Both nodes were crash-looping (fixed in firmware 0.4.1, not yet installed on `mq3-raksi-hound`) |

**The research constraint:** AI quality is bounded by labelled, comparable data, not by
model code. A smell model trained on two boards in one city would publish numbers that don't
generalise. So the order is: **stable hardware → more and better data → open data platform →
AI modules with honest evaluation → AI as an API**. Each phase below has exit criteria; we
don't start claiming model accuracy until the data exit criteria are met.

## Phase 0: Finish and stabilise (now, ~1 week)

- [ ] Firmware 0.4.1 on `mq3-raksi-hound`; confirm steady runs in Run history (> 24 h, no `panic`).
- [ ] Test on hardware: offline buffer (unplug Wi-Fi 30 min), setup hotspot, one full sample
      session (blank → ethanol → vodka).
- [ ] First reward root and first real on-chain claim (set a node to *Both*).
- [ ] Re-claim `mq135-valley-breath` so it's in the NodeRegistry.
- [ ] Optional: IPFS (`PINATA_JWT`) so every daily dataset has a CID on-chain.
- [x] CI for every repo: `tsc`, `eslint`, unit tests, `hardhat test`, firmware build, plus
      secret, dependency, and code scans (Woodpecker on `ci.roint.network`, 2026-11-03).
- [x] Production hosting: roint.network, app.roint.network, admin.roint.network on one GCP VM,
      MongoDB with daily backups, deploys with automatic rollback (2026-11-01 to 11-03).
- [ ] Monitoring and alerts (node offline rate, ingest errors, anchor wallet balance).

**Exit:** two steady nodes for 7 days, one real claim, CI green.

## Phase 1: Grow the data (weeks 2–8)

**Simulated network (2026-10-31):** while the physical network grows, the open node simulator
(`roint-user-dashboard/scripts/simulator`) runs 60 simulated ROInt Nodes in 15 cities through the
real APIs and chain (signed uploads, on-chain registration, sample sessions, labelled events).
They are marked *simulated* everywhere, earn off-chain only, and are excluded from reward roots,
so the API and AI layers can be built against realistic data without faking real data. Exit
criteria below count **real** nodes only.

Without this, every later phase is decoration.

- **More nodes:** a "founding 25" programme (friends, universities, makers in Nepal first,
  then abroad), a printable kit list, and a 1-page build guide. Target: **25 nodes, 5 cities,
  3 countries**.
- **More labels:** make labelling smell events part of the app's daily loop (notifications
  already exist); small tROINT bonus per label that later agrees with others.
- **More samples:** guided "sample campaigns" (e.g. *Coffee week*, *Rakshi and spirits*,
  *Cooking smoke*) so many owners record the same thing; this is what makes Phase 2 label
  evidence possible.
- **Environment sensors:** add temperature/humidity (BME280/BME688) support in firmware;
  MQ readings drift with both, so every serious model needs them.
- **Data quality:** per-node drift tracking, automatic exclusion of nodes whose baseline is
  unstable, published data-quality score per node.

**Exit:** ≥ 25 active nodes, ≥ 500 labelled events, ≥ 300 sample sessions across ≥ 10 labels
with ≥ 5 different nodes each.

## Phase 2: The open data & API platform (weeks 4–12, in parallel)

Turn today's internal JSON routes into a real public developer platform.

### 2.1 ROInt Open API v1

- **Versioned and stable:** `/v1/...`, with a written deprecation policy; today's `/api/*`
  routes stay for the app.
- **OpenAPI 3.1 spec** as the single source of truth (lives in `roint-network-core`),
  validated in CI against the implementation.
- **Resources:**

| Group | Endpoints (examples) |
|---|---|
| Data | `GET /v1/nodes`, `/v1/nodes/{id}`, `/v1/readings?node=&from=&to=&sensor=`, `/v1/uploads`, `/v1/datasets/{day}` (CSV/Parquet), `/v1/sessions`, `/v1/events` |
| Live | `GET /v1/stream` (Server-Sent Events: uploads, events, commitments) |
| Proofs | `GET /v1/uploads/{hash}/proof`, `/v1/commitments`, `POST /v1/verify` (check a reading or file against the chain) |
| Rewards | `GET /v1/rewards/{address}`, `/v1/rewards/epochs/{n}` |
| AI | `GET /v1/models`, `/v1/models/{id}` (model card), `POST /v1/models/{id}/predict` |

### 2.2 API gateway (free, fair, open)

- **Free API keys**, created by **Sign-In with Ethereum** (wallet signs a message; no email,
  no password) or GitHub login. Keys are shown once and stored hashed.
- **Tiers, all free:** anonymous (low rate, for trying things), keyed (higher), research
  (raised on request for universities). Token-bucket rate limits per key and per IP.
- **Usage dashboard** in the app: requests per day, errors, limits; revoke and rotate keys.
- Same-origin app traffic is never rate-limited by the public gateway.
- Built first inside the Next.js server (proxy + MongoDB counters, Redis later); moved to a
  standalone gateway service (`roint-network-core`) when traffic needs it.

### 2.3 Developer portal: `roint.network/developers`

- Quickstart (first request in 2 minutes), API reference generated from the OpenAPI spec
  with "try it" calls, guides (verify a reading yourself, rebuild a reward root, train on the
  open dataset), changelog, status page.

### 2.4 SDKs (all open source)

- **TypeScript** `@roint/sdk` 1.0: generated client from the spec + the hand-written
  crypto/proof helpers we already have.
- **Python** `roint` (new; researchers live in Python): client, pandas/Parquet loaders for
  datasets, signature and Merkle-proof verification, Jupyter notebooks.
- Publish to npm and PyPI with provenance.

### 2.5 Open data, properly

- Daily datasets in **CSV and Parquet**, with a **data card** (schema, sensors, known
  limitations, licence) and the hash on-chain (already done for CSV).
- Licences: code Apache-2.0 (unchanged); **data CC BY 4.0**; models per model card
  (default Apache-2.0 weights).
- Mirror datasets to IPFS and to a research hub (e.g. Hugging Face Datasets / Zenodo with a
  DOI) so papers can cite them.

**Exit:** `/v1` + spec + portal live; keys, limits, and usage dashboard working; TS 1.0 and
Python 0.1 published; one external developer has built something on it.

## Phase 3: AI modules (weeks 8–20)

"AI module" = a versioned, documented, openly downloadable model that the API serves. The
admin console is where modules are **built**; the API is where they are **used**.

### 3.1 The modules (research order)

| # | Module | Input → output | Why it's first-class |
|---|---|---|---|
| A | **Air anomaly** (environment) | a node's readings → "unusual air now" with confidence | Needs no labels; useful from day one for pollution and smoke alerts |
| B | **Sensor calibration / normalisation** | raw MQ + temperature/humidity → drift-corrected, cross-board comparable signal | Makes every other module work across different boards |
| C | **Smell classifier v2** | a sample session's fingerprint (normalised by the ethanol reference) → label + confidence | The core "open nose"; replaces today's event kNN for samples |
| D | **Label evidence (Phase 2 Gates 4–5)** | a new session vs other owners' sessions of the same label → verified / probable / unverifiable | Turns samples from "genuine" into "probably what they say" |
| E | **Node trust score** | a node's history → reliability score | Weights data and rewards; flags spoofed or broken nodes |
| F (later) | **On-device (TinyML) inference** | runs a small model on the ESP32-S3 | Offline detection; privacy |

### 3.2 Doing the science honestly

- **Evaluate across devices, not within them:** leave-one-node-out and leave-one-city-out
  validation; a random split would leak a board's quirks into the test set.
- **Fixed public benchmarks:** frozen dataset snapshots with hashes; every model reports on
  the same benchmark; a public leaderboard of models.
- **Model cards** for every version: training data snapshot (hash), code commit, metrics per
  sensor type and per city, known failure modes, intended and out-of-scope uses.
- **Never** present a module's output as a lab measurement; MQ sensors are qualitative.

### 3.3 Model provenance on-chain (our differentiator)

When a module version is published, commit on Peaq: `ROINT-MODEL:v1:<id>:<version>:<sha256
of weights>:<dataset snapshot hash>`. Anyone can then prove which data trained which model
and that the weights they downloaded are the published ones, the same pattern as our data
proofs, extended to AI.

### 3.4 AI Studio in the admin console

1. **Dataset builder:** filter sessions/events/readings → frozen snapshot (hash, size, data card).
2. **Train:** run a training job (Python worker in `roint-network-core`; scikit-learn first,
   PyTorch later) on a snapshot with a config.
3. **Evaluate:** benchmark metrics, confusion matrix, per-node breakdown, comparison with the
   current version.
4. **Publish:** write the model card, upload weights (IPFS + repo), commit provenance on-chain,
   make it live in `/v1/models` (canary first), or roll back.
5. **Monitor:** prediction volume, confidence drift, disagreement with new labels.

Every action audit-logged; training code and weights public even though the console is private.

**Exit:** modules A–C live in `/v1/models` with model cards and on-chain provenance;
benchmark leaderboard public; D in beta.

## Phase 4: Community & scale (from ~week 16)

- **Contributor rewards beyond uploads:** tROINT for labels that agree, for sample campaigns,
  and for model contributions that beat the benchmark (paid through the same Merkle roots).
- **ROInt Verifier** (`roint-network-node`): open software anyone can run to recompute
  Merkle roots, check proofs and reward roots against Peaq, and publish a signed report:
  independent verification without trusting our server.
- **Community models:** anyone can submit a model against the public benchmark; accepted ones
  are served by the API with credit.
- **Mainnet path:** external audit of the three contracts, multisig admin, timelock on limits,
  then Peaq mainnet.
- **Governance:** public RFC process in the docs repo for API, data schema, and reward changes.

## How the repositories map to this

| Repo | Role in the roadmap |
|---|---|
| `roint-user-dashboard` | `/v1` endpoints (first version), developer portal, keys and usage pages, model pages |
| `roint-network-core` | OpenAPI spec, gateway service, training workers, benchmark tooling |
| `roint-network-node` | ROInt Verifier |
| `roint-sdk` | TypeScript SDK 1.0 (generated + proofs); new sibling repo `roint-sdk-python` |
| `roint-contracts` | Model provenance (optional contract), audit, mainnet |
| `roint-firmware` | BME280/688 support, stability, later TinyML |
| `roint-admin-dashboard` (private) | AI Studio, API key administration, abuse handling |
| `docs` | Data cards, model cards, RFCs, this roadmap |

## The next 10 concrete tasks

1. Install 0.4.1 on `mq3-raksi-hound`; 24-hour stability check.
2. First reward root and claim; re-claim `mq135-valley-breath`.
3. ✅ CI for all repos on every push and PR, since 2026-11-03 on Woodpecker (`ci.roint.network`) with gitleaks, Trivy, and Semgrep scans in front (type check, lint, unit tests, build; the dashboard also runs the `/v1` contract check against a MongoDB service with seeded simulated nodes; Python SDK on 3.9–3.13) (2026-10-31).
4. ✅ OpenAPI 3.1 spec for `/v1` (`roint-network-core/openapi/roint-v1.yaml`, 22 paths incl. a first AI module) and its implementation in `roint-user-dashboard/app/v1`, checked by `npm run test:api` (2026-10-31).
5. ✅ Free API keys with Sign-In with Ethereum (EIP-4361), per-tier rate limits on `/v1` with `X-RateLimit-*`/`429`, and the `/app/api` page (create, copy once, revoke, 30-day usage); spec v1.1.0 (2026-10-31).
6. ✅ `/developers` portal: overview and quickstart, a reference generated from the spec with code samples (curl / JavaScript / Python) and live *Try it*, and verified guides (Merkle proof to Peaq, dataset hash, reward root, pandas, limits) (2026-10-31). Building the guides found and fixed a dataset export that no longer matched its on-chain hash after late readings.
7. ✅ Python SDK `roint` 0.1.0 (`roint-sdk-python`, standard library only): client for every `/v1` endpoint with paging and 429 retry, upload proof → Peaq verification, dataset hash checks, reward trees (`[rewards]`), pandas helpers (`[pandas]`); offline + live tests. The live tests found that Peaq's RPC rejects urllib's default User-Agent (2026-10-31). Published 2026-12-16: [`roint` on PyPI](https://pypi.org/project/roint/) and [`@roint/sdk` on npm](https://www.npmjs.com/package/@roint/sdk), released from GitHub with trusted publishing.
8. ✅ Parquet for every published day (same rows as the on-chain CSV, typed, plus simulated/city/country) and a data card endpoint (contents, columns, provenance, citation, CC BY 4.0, limitations); spec v1.2.0 (2026-10-31).
9. Firmware: BME280 temperature/humidity channel.
10. ✅ Module A, `air-anomaly` 0.1.0: unsupervised, each board judged against its own last
    2 hours (rolling median/MAD of log readings, robust z, enter 4 / exit 2 over 3 minutes,
    baseline frozen during an event). Served at `/v1/models/air-anomaly/predict` (a node, or
    your own readings) and `/v1/anomalies` (the whole network now), shown as *Unusual air now*
    on the explorer. Model card with a reproducible synthetic benchmark (`npm run
    models:benchmark`: 820 planted episodes, recall 0.99, precision 0.85, 0.28 false alarms per
    sensor-day; real boards are noisier, so these are upper bounds until measured on labelled
    real data). Its fingerprint (SHA-256 of method + parameters) is committed on Peaq as
    `ROINT-MODEL:v1:air-anomaly:0.1.0:<fingerprint>` (block 11410586). The registry in
    `app/lib/models.ts` (card + predict + fingerprint + commitment) is the template for every
    later module; spec v1.3.0 (2026-10-31).
