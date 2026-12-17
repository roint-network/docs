# ROInt.network documentation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25315777.svg)](https://doi.org/10.5281/zenodo.25315777)

The handbook for ROInt.network (Real-time Olfactory Intelligence Network): an open network of
low-cost electronic noses that sign their readings, with proofs and node identities on the Peaq
blockchain and open AI models trained on the data.

**Start here: [the handbook](handbook/README.md).** It describes the whole system as it runs today.

| Chapter | What it covers |
|---|---|
| [1. System overview](handbook/01-overview.md) | What ROInt is, the repositories, current status |
| [2. Architecture](handbook/02-architecture.md) | How nodes, the network server, Peaq, and the apps fit together |
| [3. Node identity & security](handbook/03-identity-and-security.md) | Chip keys, signatures, replay protection, hardware verification |
| [4. Data pipeline](handbook/04-data-pipeline.md) | From a signed upload to an open dataset |
| [5. On-chain layer](handbook/05-on-chain.md) | NodeRegistry, Merkle commitments, tROINT, reward claims |
| [6. Firmware](handbook/06-firmware.md) | The ROInt Node firmware for ESP32 / ESP32-S3 |
| [7. Applications](handbook/07-applications.md) | The website, explorer, contributor app, and Open API |
| [8. Operations](handbook/08-operations.md) | Running the network: environment, hosting, backups |
| [9. Decisions & roadmap](handbook/09-decisions-and-roadmap.md) | Why things are built the way they are |
| [10. Glossary](handbook/10-glossary.md) | The words we use and what they mean |
| [11. Sample collection and validation](handbook/11-sample-validation.md) | How labelled samples are recorded and checked |
| [12. Roadmap](handbook/12-roadmap.md) | Open data, open API, open AI |

The user-facing guides (quickstart, rewards, troubleshooting) are on the website at
[roint.network/docs](https://roint.network/docs/quickstart). Logo, colours, and usage rules are at
[roint.network/brand](https://roint.network/brand).

## Contributing

Corrections and additions are welcome as pull requests. Please keep what is built and what is
planned clearly apart. See [CONTRIBUTING.md](https://github.com/roint-network/.github/blob/main/CONTRIBUTING.md).

## Licence

The documentation is licensed under [CC BY 4.0](LICENSE): share and adapt it with credit. ROInt
code is Apache-2.0 and open datasets are CC BY 4.0; see each repository's `LICENSE`.
