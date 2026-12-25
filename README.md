![Field notes by somsom786](assets/field-notes.svg)

On one RTX 4070, four slots answered sooner. Two finished **315–317 of 345** requests correctly and on time, versus **284–293** with four. The result applies to that workload. [Replay the comparison](https://somsom786.pages.dev/writing/first-token-isnt-finish/#bench-title) · [Read the replication notes](https://github.com/somsom786/inference-audit/blob/f48d49aa1574acaa45dffc52e944b6aa95d866c5/validation/INDEPENDENT_REPLICATION.md)

## Selected work

- **[Inference Audit Labs](https://github.com/somsom786/inference-audit)** measures what local models get right and finish on time.
- **[FORGE](https://github.com/somsom786/forge#verification)** records the checks for the Git revision you approve. A Windows walkthrough shows the review, check and merge.
- **[PULSE](https://github.com/somsom786/pulse-windows-monitor)** shows where Windows disk scans lose coverage. [Read about the 1.61 TB vs. 1.67 TB gap](https://somsom786.pages.dev/writing/disk-coverage/).
- **[Agentic AI Security Lab](https://github.com/somsom786/agentic-ai-security-lab)** checks permissions and retries in a fictional support inbox. [See the seven recorded cases](https://github.com/somsom786/agentic-ai-security-lab/blob/main/docs/evidence/evaluation.json).
- **[CloudBrowser](https://github.com/somsom786/cloud-browser)** — custom Chromium browser for trading memecoins with split-view workspaces and token-risk/scam protection ([cloudbrowser.fun](https://cloudbrowser.fun)).

[Notebook](https://somsom786.pages.dev/) · [Graph-coloring handoff](https://somsom786.pages.dev/writing/axiom-handoff/) · [Ten-game chess experiment](https://somsom786.pages.dev/writing/ego-ten-games/)

<details>
<summary>Benchmarks, project evidence, and implementation notes</summary>

## Inference optimization — measured results

| Research | Result | Evidence |
| --- | --- | --- |
| Inkling-2-Mini hybrid tensor placement | **+37.8% decode**, **+55.2% 8K prefill**, **67–70% lower startup time** vs safe auto-fit | [Technical report](https://github.com/somsom786/inference-audit/blob/main/docs/case-study/INKLING_HYBRID.md) |
| Forge Qwen3.5-9B speculative decoding | **+23.5% structured Python**, **+16.5% 4K-context code**, 19/19 identical outputs | [MTP study](https://github.com/somsom786/inference-audit/blob/main/docs/case-study/FORGE_MTP.md) |
| Qwen3-8B mixed-load audit | Identified a configuration with **+57.7% burst throughput** but reduced deadline-qualified useful work | [Claims ledger](https://github.com/somsom786/inference-audit/blob/main/docs/publication/CLAIMS_LEDGER.md) |

These are controlled local measurements on a single RTX 4070, with model-, engine- and workload-specific qualification. See the reports for baselines, negative results and reproducibility.

## Selected engineering projects

- **[Inference Audit Labs](https://github.com/somsom786/inference-audit)** — Open-source benchmarking CLI, GPU telemetry, workload-qualified capacity measurement, offline evidence verification and HTML audit reports. Experimental vLLM observability.
- **[FORGE](https://github.com/somsom786/forge)** — Tauri/Rust/React/Node developer workbench with isolated Git worktrees, human tool approvals, revision-bound checks and proof packs. Published results: 52 Node, 295 Rust and 100 UI tests passed.
- **[PULSE](https://github.com/somsom786/pulse-windows-monitor)** — Windows systems diagnostics with NTFS storage exploration, process and memory telemetry, SQLite history and CSV export.
- **[Agentic AI Security Lab](https://github.com/somsom786/agentic-ai-security-lab)** — Python/SQLite tool authorization gateway. Seven synthetic scenarios passed; six out-of-policy proposals produced zero unauthorized effects; 22 automated tests.
- **[CloudBrowser](https://github.com/somsom786/cloud-browser)** — Custom Chromium browser (`MPL-2.0`, built with `Bb`) for trading memecoins, with split-view workspaces and scam/token-risk checks ([cloudbrowser.fun](https://cloudbrowser.fun)).

## Technical focus

LLM serving · llama.cpp · GPU memory placement · speculative decoding · benchmark methodology · Python · TypeScript · Rust/Tauri · SQLite · Git · automated verification · agent authorization

My independent projects use AI-assisted implementation, with human-directed requirements, experimental design, evaluation and review. Published evidence and limitations are available in the linked repositories.

Open to professional opportunities in AI infrastructure, technical operations, software QA, developer tooling and applied research.

</details>

<details>
<summary>On-chain research archive</summary>

## Financial research & blockchain intelligence

**5 approved Arkham Intelligence bounties · 4.9K ARKM in total bounty earnings**

- [Find the Scammers — original 5-page investigation (PDF)](research/reports/find-the-scammers-2023.pdf) — approved bounty, 978.53 ARKM.
- [Track the Scammers — original 5-page investigation (PDF)](research/reports/track-the-scammers-2023.pdf) — approved bounty, 978.53 ARKM.
- [Gas Guzzler — historical Ethereum expenditure study (PDF)](research/reports/gas-guzzler-2023.pdf) — approved bounty, 969.26 ARKM.
- [Complete research portfolio and approval evidence](research/README.md).

</details>
