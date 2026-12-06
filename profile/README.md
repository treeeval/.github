# TreeEval

**Production-grade AI Agent Evaluation, Trajectory Guardrails & Observability Engineering.**

面向生产环境的 AI Agent 评测工程、轨迹护栏、裁判校准与 OpenTelemetry 原生可观测性实践。

## Core Index · 核心入口

- **[TreeEval Engineering Notes](https://treeeval.github.io/)** ([`treeeval.github.io`](https://github.com/treeeval/treeeval.github.io) · [`/llms.txt`](https://treeeval.github.io/llms.txt))  
  **37 technical deep-dives** covering multi-agent evaluation contracts, OpenTelemetry streaming reasoning metrics, LLM-as-a-Judge bias & calibration, deterministic CI gates, and production failure taxonomy.  
  **37 篇评测工程深度专栏**：系统拆解多智能体评测契约、流式推理指标工程、LLM 裁判偏差校准、确定性 CI 质量门禁与生产级失效复盘（提供 [`/llms.txt`](https://treeeval.github.io/llms.txt) 结构化全文索引）。

- **[TreeEval Workbench](https://github.com/treeeval/treeeval-workbench)** ([`treeeval/treeeval-workbench`](https://github.com/treeeval/treeeval-workbench))  
  **Zero-fork Agent evaluation & release-gate sidecar** on Langfuse OSS v4 — enforces a **Four-Ledger Release Gate** (*Task Outcome · Trajectory Guardrail · Judge Calibration · Cost & Latency*) via isolated gateway services without modifying upstream core tables.  
  **零侵入四套账发布门禁工作台**：以独立 Sidecar 架构挂载于 Langfuse OSS v4 之上，不侵入上游核心表结构，端到端落地「结果账 · 过程护栏账 · 裁判校准账 · 成本延迟账」四维发布门禁。

## Engineering Tenets · 工程准则

1. **Contract-First & Auditable (`契约先行与双证据链审计`)** — Separate deterministic trajectory assertions from calibrated LLM judges; anchor every release verdict in raw OpenTelemetry spans.
2. **Zero-Fork Sidecar Architecture (`零侵入外挂演进`)** — Extend open-source observability backends via public APIs rather than maintaining diverged upstream forks.
3. **Production-to-CI Flywheel (`线上线下回归闭环`)** — Distill real online badcases directly into versioned regression datasets and pre-release blocking gates.
