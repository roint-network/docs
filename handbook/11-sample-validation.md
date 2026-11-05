# 11. Sample collection and validation (Phase 1)

## Two ways to take part

Every node has a `purpose`: **environment** (default: continuous air data, set up once),
**samples** (guided recordings of named samples), or **both**. It is chosen in the join
wizard and changed by the owner (`POST /api/nodes/<id>/purpose`, wallet-signed
`ROInt.network node purpose\nNode: …\nPurpose: …\nIssued: …`). Samples-only nodes still
upload continuously (that is their command channel and health signal) but earn no
environment rewards.

## Why validation is probabilistic

One MQ-3/MQ-135 reading can't prove a label: both sensors respond to families of gases.
So the goal is "how much independent evidence supports this label?", and every recording
gets a status rather than a yes/no. Raw recordings are kept (open data) so they can be
re-scored as models improve.

## Session protocol

| Step | What happens |
|---|---|
| Start | Owner signs `ROInt.network sample session\nNode: …\nKind: sample|blank|reference\nLabel: …\nIssued: …`; `POST /api/sessions` checks owner, purpose, firmware ≥ 0.4.1, node online, **steady (fewer than 2 restarts in 5 min)**, one session at a time, ≤ 30/day, and that the label is one the node's sensors can sense or a custom name (`custom:<name>`, 2–40 characters). A 16-byte code is created; pick-up window 10 min. |
| Pick-up | The ingest reply to the node's next live upload carries `session {id, code, baseline_s, exposure_s, recovery_s, interval_ms}`. |
| Acknowledge | Node POSTs `/api/sessions/<id>/start` (device-signed, with the code, boot ID, uptime) → `running`, `startReceivedAt` on the server clock. |
| Record | 60 s baseline, 45 s exposure (~2 cm), 120 s recovery, 1 point/s per channel. Environment uploads pause. |
| Deliver | Node POSTs the full recording (≤ 300 points/channel, `raw` + `mv`) to `/api/sessions/<id>/data`, device-signed. Gates run; result stored with the SHA-256 of the signed body. |
| Settle | Not picked up in 10 min → `expired`; started but no data within protocol + 5 min → `failed`. |
| Cancel | The owner can cancel a waiting or running session (`POST /api/sessions/<id>/cancel`, wallet-signed `ROInt.network cancel sample session`) → `failed`, "Cancelled by the owner"; a late delivery is refused. |

`SAMPLE_PROTOCOL=baseline,exposure,recovery` (seconds) shortens the protocol for tests only.

## Signal model (Gate 3 basis)

MQ module: `AOUT = Vc·RL/(RL+Rs)`, read through the 12 kΩ/20 kΩ divider (`pin = AOUT·20/32`),
Vc = 5000 mV. `Rs/RL = (Vc − AOUT)/AOUT`. **Response = R0/Rs − 1**, where R0 is the mean
Rs over the last 30 s of baseline. Dividing by the node's own R0 cancels the unknown load
resistor, which makes boards built by different people comparable.

Features per channel: peak response (exposure + 15 s), rise time to 90 %, recovery time to
50 %, area, initial slope (first 10 s), baseline noise and drift, SNR, residual at the end.
With both sensors: **MQ-3/MQ-135 peak ratio** (selectivity fingerprint).

## Gates (`app/lib/sessions.ts`, thresholds in `THRESHOLDS`)

| Gate | Checks |
|---|---|
| 1 · Integrity | firmware ≥ 0.4.0; uptime ≥ 180 s at start (heater warm); uptimes span the protocol ±10 % and same boot (no restart); interval within 100 ms; ≥ 95 % of points; ≤ 2 % saturated/zero; **server wall-clock**: delivered ≥ 90 % of the protocol duration after the start acknowledgement (no instant, pre-made recordings) |
| 2 · Physics | baseline drift ≤ 0.03; **blank**: no response (peak < 3 % or SNR < 3); **sample/reference**: SNR ≥ 5 and peak ≥ 5 %, rises during exposure, residual ≤ 50 % at the end, and (when calibrated) peak ≥ max(3 × blank, blank + 3 %) |
| 3 · Normalization | peaks relative to the node's ethanol reference; samples require a calibrated node (blank + reference) |

Statuses: `waiting` → `running` → `unverified` (sample passed 1–3) / `calibrated` (blank or
reference passed; stored in `nodes.calibration`) / `rejected` / `expired` / `failed`.

## Labels

`SAMPLE_LABELS` lists what MQ-3 (alcohol-type) and MQ-135 (ammonia/smoke/benzene-type) can
plausibly sense (`strong`/`weak`/`none`). Only labels a node's sensors can sense are offered;
fresh milk and water are listed as `none` (need a BME688-class sensor). Owners can also
type their own name ("Something else"); nothing is known about whether MQ sensors can tell
it apart, so its result stays unverified until others record the same thing (Phase 2).

No person approves samples: the gates decide automatically. `expired` / `failed` mean no
recording arrived (not picked up, or cancelled); the first real expiry (2026-10-31) was a
node crash-looping on firmware 0.4.0.

## Phase 2 (next)

- **Gate 4 · label evidence:** likelihood of the fingerprint under each label, using trusted
  recordings from *other* owners only (no self-confirmation); statuses `verified` (≥ 85 % and
  ≥ 3 independent owners incl. a reference node), `probable` (50–85 %), `unverifiable yet`.
- **Gate 5 · track record:** Beta prior per node/owner (verified hardware starts higher),
  updated by confirmations and contradictions; posterior confidence = trust × evidence.
- Commit session hashes and results on-chain; rewards for sessions after verification.
- Reference nodes (lab-run, known samples) to bootstrap the library.

## Tests

`tests/sessions.test.ts` (synthetic MOS physics: genuine response, blank, clean air as a
sample, below-blank, restart, cold heater, old firmware, gaps, saturation, drift). The
end-to-end run (simulated 0.4 nodes, real P-256 signatures, real waiting, browser) covers
purpose rules, rewards, calibration, the guided UI, an instant delivery, clean air claimed
as vodka, a wrong code, and a foreign key: 24/24.
