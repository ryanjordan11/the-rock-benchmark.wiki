# Rock Bench

Rock Bench evaluates whether an AI system can reproduce required information exactly across turns and context.

Many benchmarks use AI judges to score answers. Rock Bench instead compares each response character-for-character against a fixed expected output. Each check is deterministic: the answer either matches or it doesn’t.

## What it measures

- **Memory recall** — exact recall across turns and context
- **Deterministic scoring** — compare responses against fixed ground truth
- **Drift detection** — identify changes or contradictions in recalled information
- **Reproducible results** — report results that can be checked against the test data

## Reported benchmark results

The project reports **10,088,169 characters reproduced verbatim across 274 tests, with 0 failures**, verified using SHA-256.

- **Tested system:** Ubiquitous AI
- **Reported result:** 0 failed exact-match checks
- **Verification:** SHA-256
- **As of:** November 28, 2026

These figures describe the reported test run. They are not a guarantee that every model or system will achieve the same result on other tests.

## How scoring works

Each response is compared with its required output. A response passes only when it matches exactly; differences are recorded as failures. SHA-256 can be used to verify that the tested content has not changed.

## Run a benchmark

Visit [the Rock Bench project site](https://rockbench.dev) to learn more or run a benchmark.

## Important note

An exact-match benchmark measures whether outputs match the specified expected text. It does not, by itself, establish that a system never hallucinates or will remember perfectly in every situation.