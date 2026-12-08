# Open Muse on Two Macs: Research Plan

Status: DRAFT, awaiting Ted's review. Nothing here has been executed yet. After review, the plan runs and results land in this repo.

## What "open muse" is (verified Dec 8, 2026)

- Muse Spark Open: Meta's open-weight release of Muse Spark, its agentic and coding model. Released October 15, 2026.
- 816B-parameter mixture-of-experts with 42B active parameters. Weights on Hugging Face as `meta-models/Muse-Spark-Open-816B-A42B`, in BF16 and NVFP4 formats.
- License: Muse Model License, with limited commercial terms. Read before any production use.
- Officially available two ways: Meta's hosted Model API, or self-hosted from a downloaded checkpoint served with SGLang, vLLM, or another runtime.
- Meta's broader open-weight family also includes Muse Glimmer (open-weight, smaller, runs on your own hardware). A smaller variant may matter if 816B does not fit two Macs.

Sources:
- https://dev.meta.ai/models/muse-spark-open
- https://dev.meta.ai/docs/muse-spark-open
- https://huggingface.co/collections/meta-models/muse-spark-open
- https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B

## Context and constraint

Ted's friend wants local hosting because his work carries high security requirements, so a managed cloud model (a "controlled GPU like Claude") is a risk. That drives two tracks:

- Track A: run Muse Spark Open on two Macs.
- Track B (alternative): a different top open-weight model on a dedicated local GPU server he can procure.

Both tracks answer the same benchmark, harness, and limits questions. Security framing (no data leaving his hardware) applies to both.

## Research questions

### 1. Benchmark comparison: Muse Spark Open vs Claude Opus vs Claude Sonnet

- Science: verify current headline science benchmarks (GPQA Diamond, MMLU-Pro, frontier math such as AIME) and pull each model's scores.
- Coding: SWE-bench Verified, Terminal-Bench, LiveCodeBench, and other current agentic-coding evals.
- Design / machine design: investigate whether any benchmark exists for machine or engineering design (CAD generation, engineering reasoning, spatial/mechanical tasks). If none exists, say so explicitly and document the nearest proxies instead.
- Compare like for like: note which numbers come from Meta-authored eval suites vs third-party or Anthropic-published results, and record the date of every figure.

Sources to use: Meta model card, Anthropic model cards, Artificial Analysis, LMArena, and independent evaluations.

### 2. Harness: a Claude-Code-like front end that can route to the local model

Goal: Ted's friend knows Claude Code. In the ideal state, the same style of harness routes prompts to the locally hosted Muse Spark Open (and optionally falls back to Claude).

- Requirements: agentic coding workflow, support for an OpenAI-compatible endpoint, and routing between Anthropic's API and a local server.
- Candidates to evaluate: Claude Code behind a proxy/router, OpenCode, Aider, Cline / Roo Code, and LiteLLM as the routing layer.
- Deliverable: one recommended harness plus a working routing configuration.

### 3. Track A: Muse Spark Open on two Macs, and the limits

- Memory math: NVFP4 weights are roughly 400+ GB; BF16 roughly 1.6 TB. Whether two Macs can serve this depends on unified memory per machine. Verify exact checkpoint sizes.
- Distributed inference on Apple Silicon: evaluate MLX distributed serving (mlx-lm), llama.cpp RPC across machines, and exo.
- Limits to quantify: expected tokens per second, prompt-processing speed, maximum context length at a given memory budget, KV cache footprint, inter-Mac bandwidth requirements (Thunderbolt vs Ethernet), and quality loss from quantization.
- Verdict: feasible / feasible-but-slow / not feasible, with the numbers behind it.

### 4. Track B (alternative): another top open-weight model on a procured local GPU server

- Shortlist top open-weight alternatives to Muse Spark Open (for example Muse Glimmer, Qwen's flagship, gpt-oss, DeepSeek's latest) and score them on the same science, coding, and design questions as section 1.
- Size the server for each candidate: GPU count and VRAM at a sensible quantization, rough procurement cost range, and expected tokens per second.
- Compare Track A vs Track B on capability, cost, setup complexity, and security properties. A GPU server running vLLM or SGLang may be simpler than two-Mac distributed inference; say so if the evidence supports it.
- Recommend one path, with the tradeoffs explicit.

## Method

For each question: gather primary sources first, record every claim in RESULTS.md with its source URL and date, flag vendor-authored numbers, and note gaps rather than fill them with guesses. No purchases. Model weights are hundreds of GB, so nothing gets downloaded until Ted approves the plan and the target hardware is confirmed.

## Deliverables (execution phase, after Ted approves)

- RESULTS.md: benchmark comparison tables with sources and dates, plus the design-benchmark finding.
- SETUP.md: step-by-step instructions for the recommended path: hardware requirements, software install, model download, serving (two-Mac distributed or GPU server), and verification tests.
- HARNESS.md: harness / front-end setup and Claude-to-local routing configuration written for the friend.

## Open questions for Ted

1. What are the two Macs (chip and unified memory each)? This decides whether the 816B checkpoint fits at all, or whether we plan around a smaller variant.
2. Priority order among coding, science, and design?
3. Is the friend's use commercial? The Muse Model License has limited commercial terms.
4. Rough budget for the Track B server, so procurement options are realistic?
5. Does the friend's security constraint allow any cloud API at all (for example Claude as a fallback route), or must everything stay fully local?
