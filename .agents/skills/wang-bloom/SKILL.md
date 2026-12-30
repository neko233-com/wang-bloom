---
name: wang-bloom
description: "Build approximate membership filters with explicit capacity and error estimates."
---

<!-- wang-library-agent-skill:v1 -->
# wang-bloom

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-bloom`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Historical reviewed source revision: `4908fbd0ef544de520b2c13d4089a3ce67871a16` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Bloom = { git = "https://github.com/neko233-com/wang-bloom", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Bloom;`. Do not silently update an existing lock.

## Choose the API

`New`, owning `Filter.Add`, `Filter.AddMany`, `Filter.Reset`, `Contains`, `EstimatedFalsePositiveRate`, `Union`

- Size from expected population and false-positive target, test exact size/hash-count union compatibility and approximate hit behavior.

## Boundaries

- Mutators operate on the owning Filter receiver; never return a borrowed mutable filter. Incompatible Union returns an independent copy of the first operand. Int32 index limit is checked before allocation. False positives are expected; not an exact set, authorization check or durable deduplication store.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Bloom.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Bloom.test.wang --strict -j 1` and `CWANG=0 wang test tests/Bloom.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- Use canonical source and exact reviewed Git pins; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

- Canonical migration acceptance: compiler SHA-256 f8303db48a093b74e3ba1adf12b2ecd46d1b04853b11157df075572e2818b3c2, Mac arm64 source VM, strict ownership zero, 6/6 targeted tests. Other backends not rerun in this stage.
