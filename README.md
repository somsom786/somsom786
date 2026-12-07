# AI Infrastructure · GPU Inference · Software Systems

I build and evaluate AI infrastructure, local inference systems and developer tooling, with a focus on measurable performance, reproducible experiments and practical engineering.

**Founder — [Inference Audit Labs](https://somsom786.github.io/inference-audit/)**

[Research portfolio](https://somsom786.github.io/inference-audit/) · [Technical reports](https://github.com/somsom786/inference-audit) · [LinkedIn](https://www.linkedin.com/in/rayn-hasan/)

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

## Financial research & blockchain intelligence

- [Wallet-drainer ecosystem analysis](research/wallet-drainer-analysis.md) — historical fraud-intelligence research, reported losses, cross-chain incident classification and evidentiary limits.
- [Ethereum fee expenditure analysis](research/ethereum-fee-expenditure.md) — historical network economics, 15 expenditure categories and concentration calculations.
- [Research portfolio index](research/README.md) — methodology, source trail and scope.

## Technical focus

LLM serving · llama.cpp · GPU memory placement · speculative decoding · benchmark methodology · Python · TypeScript · Rust/Tauri · SQLite · Git · automated verification · agent authorization

My independent projects use AI-assisted implementation, with human-directed requirements, experimental design, evaluation and review. Published evidence and limitations are available in the linked repositories.

Open to professional opportunities in AI infrastructure, technical operations, software QA, developer tooling and applied research.
