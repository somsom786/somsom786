# AI Infrastructure & Systems Engineering

**LLM inference optimization · GPU performance · Developer tooling · AI security**

I run [Inference Audit Labs](https://somsom786.github.io/inference-audit/), an independent research and open-source engineering initiative focused on improving useful inference capacity through reproducible experiments, architecture-aware optimization and rigorous workload qualification.

[Research & tools](https://github.com/somsom786/inference-audit) · [Technical reports](https://github.com/somsom786/inference-audit/tree/main/docs/case-study) · [Sample audit](https://somsom786.github.io/inference-audit/reports/vllm-qwen3-8b-audit.html)

## Selected research results

| Experiment | Measured result |
| --- | --- |
| [Inkling-2-Mini — loop-aware tensor placement](https://github.com/somsom786/inference-audit/blob/main/docs/case-study/INKLING_HYBRID.md) | **+37.8% decode**, **+55.2% 8K prefill**, **67–70% lower startup time** vs. safe auto-fit; 6/6 local acceptance checks |
| [Forge Qwen3.5-9B — native MTP](https://github.com/somsom786/inference-audit/blob/main/docs/case-study/FORGE_MTP.md) | **+23.5% structured Python**, **+16.5% 4K-context code**, 19/19 identical outputs in extended tests |
| [Qwen3-8B — concurrency and goodput](https://github.com/somsom786/inference-audit/blob/main/docs/case-study/LABS_TECHNICAL_REPORT.md) | **+57.7% burst throughput**, but fewer correct on-time requests under a mixed workload |

Results are from controlled local single-GPU experiments on an RTX 4070, not enterprise production validation. [Claims ledger and evidence](https://github.com/somsom786/inference-audit/blob/main/docs/publication/CLAIMS_LEDGER.md).

## Engineering portfolio

| Project | Engineering focus |
| --- | --- |
| [Inference Audit Labs](https://github.com/somsom786/inference-audit) | Python CLI for inference benchmarking, deadline-qualified capacity, evidence verification and offline audit reports; experimental vLLM observability. |
| [FORGE](https://github.com/somsom786/forge) | Rust/Tauri, React and Node.js workbench for coding agents: isolated Git worktrees, approval gates, revision-bound test evidence and proof packs. Published local verification: **52 Node + 295 Rust + 100 UI tests passed**. |
| [Agentic AI Security Lab](https://github.com/somsom786/agentic-ai-security-lab) | Python/SQLite authorization gateway, exact action scope, approval binding and transaction receipts. **7/7 synthetic scenarios**, zero unauthorized effects across 6 out-of-policy proposals; 22 tests. |
| [PULSE](https://github.com/somsom786/pulse-windows-monitor) | Local Windows system monitoring and diagnostics: NTFS storage exploration, process and memory inspection, SQLite telemetry history, Rust/Tauri and React. |

## Technical interests

GPU memory placement · Quantization · Prefill and decode · Speculative decoding · Workload qualification · Local model serving · Developer infrastructure · Agent authorization · Reproducible evaluation

**Engineering approach:** define measurable objectives, investigate bottlenecks, compare against explicit baselines, review implementation and report results alongside their limitations. Projects combine human-led requirements, experiment design and review with AI-assisted implementation.

Open to collaboration on inference systems, evaluation, developer tools and secure AI workflows.