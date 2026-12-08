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

Ted's friend wants local hosting because his work carries high security requirements. Everything must stay fully local: no cloud API, no managed model, no fallback to Anthropic or any other hosted service. Use is possibly commercial, single user. That drives two tracks:

- Track A: run Muse Spark Open on two Macs, using Meta's own recommended Mac hardware.
- Track B (alternative): a different top open-weight model on a dedicated local GPU server he can procure, at two budget points: about $50k, and a low-cost rig at about $20k.

Both tracks answer the same benchmark, harness, and limits questions. Security framing (no data leaving his hardware) applies to both. Because use is possibly commercial, the plan includes a license review step.

Decisions locked by Ted (Dec 8, 2026):

- Benchmark priority: coding first, then design, then science.
- Fully local only, no cloud API fallback.
- Hardware budgets: ~$50k primary, ~$20k low-cost alternative.

## Research questions

### 1. Benchmark comparison: Muse Spark Open vs Claude Opus vs Claude Sonnet

Priority order: coding, then design, then science.

- Coding (first): SWE-bench Verified, Terminal-Bench, LiveCodeBench, and other current agentic-coding evals.
- Design / machine design (second): investigate whether any benchmark exists for machine or engineering design (CAD generation, engineering reasoning, spatial/mechanical tasks). If none exists, say so explicitly and document the nearest proxies instead.
- Science (third): verify current headline science benchmarks (GPQA Diamond, MMLU-Pro, frontier math such as AIME) and pull each model's scores.
- Compare like for like: note which numbers come from Meta-authored eval suites vs third-party or Anthropic-published results, and record the date of every figure. The Claude numbers are a capability reference only; Claude itself is ruled out for deployment because nothing may leave his hardware.

Sources to use: Meta model card, Anthropic model cards, Artificial Analysis, LMArena, and independent evaluations.

### 2. Harness: a Claude-Code-like front end for the local model

Goal: Ted's friend knows Claude Code. The ideal state is the same style of agentic harness driving the locally hosted model. Because nothing may call a cloud API, the harness must run against a local OpenAI-compatible endpoint only; Claude Code itself is a UX reference, not a deployment option, since it talks to Anthropic.

- Requirements: agentic coding workflow, fully local operation against an OpenAI-compatible endpoint (vLLM, SGLang, or mlx-lm server), no required cloud calls.
- Candidates to evaluate: OpenCode, Aider, Cline / Roo Code, and LiteLLM as a local routing layer. Verify each one works with no external API dependency.
- Deliverable: one recommended harness plus a working local configuration.

### 3. Track A: Muse Spark Open on two Macs, and the limits

Meta's recommended Macs (per its official Mac cookbook, https://dev.meta.ai/docs/cookbook/muse-spark-open-mac):

- Two Mac Studio computers with the M5 Ultra chip and 512 GB of unified memory each, or four Mac Studios with 256 GB each.
- macOS 26.2 or later, MLX 0.30.1 or later, direct Thunderbolt 5 link between the machines, mlx-lm as the serving harness. Meta's stated setup time is about 4 hours.
- The model does not fit in one Mac's memory; roughly a terabyte of unified memory is required.

Execution phase: verify these requirements against the cookbook itself, price the recommended two-Mac-Studio configuration at current Apple retail (and compare against the ~$50k and ~$20k budget points), and check third-party reports for real-world results.

Remaining Track A questions:

- Memory math: NVFP4 weights are roughly 400+ GB; BF16 roughly 1.6 TB. Verify exact checkpoint sizes and what the 512 GB-per-Mac setup implies about quantization.
- Distributed inference on Apple Silicon: Meta's cookbook uses mlx-lm across Thunderbolt-linked Mac Studios; also evaluate llama.cpp RPC and exo as alternatives.
- Limits to quantify: expected tokens per second, prompt-processing speed, maximum context length at a given memory budget, KV cache footprint, inter-Mac bandwidth requirements, and quality loss from quantization.
- Verdict: feasible / feasible-but-slow / not feasible on the recommended hardware, with the numbers behind it.

### 4. Track B (alternative): another top open-weight model on a procured local GPU server

Two budget points:

- Primary: about $50k.
- Low-cost rig: about $20k, in case the larger budget is not available.

For each budget point:

- Shortlist top open-weight alternatives to Muse Spark Open (for example Muse Glimmer, Qwen's flagship, gpt-oss, DeepSeek's latest) and score them on the same coding, design, and science questions as section 1, in that priority order.
- Size the build for each candidate: GPU count and VRAM at a sensible quantization, expected tokens per second, and what each budget buys from workstation and server vendors. State plainly which models fit at $20k that do not at $50k, and vice versa.
- Compare Track A vs Track B on capability, cost, setup complexity, and security properties. A GPU server running vLLM or SGLang may be simpler than two-Mac distributed inference; say so if the evidence supports it.
- Recommend one path per budget, with the tradeoffs explicit.

### 5. License review (because use is possibly commercial)

- Read the Muse Model License in full (linked from the Hugging Face repo) and answer: does it permit commercial use by a single user, what restrictions apply, and are there reporting or registration duties?
- Do the same for any Track B shortlisted model. Flag anything that would block the friend's use before he buys hardware.

## Method

For each question: gather primary sources first, record every claim in RESULTS.md with its source URL and date, flag vendor-authored numbers, and note gaps rather than fill them with guesses. No purchases. Model weights are hundreds of GB, so nothing gets downloaded until Ted approves the plan and the target hardware is confirmed.

## Deliverables (execution phase, after Ted approves)

- RESULTS.md: benchmark comparison tables with sources and dates, plus the design-benchmark finding and the license review.
- SETUP.md: step-by-step instructions for the recommended path: hardware requirements and pricing, software install, model download, serving (two-Mac distributed or GPU server), and verification tests.
- HARNESS.md: harness / front-end setup for the fully local configuration, written for the friend.

## Sources (citations for every claim above)

Ted asked for URL citations for his friend's reference. Every factual claim in this plan, and later every claim in RESULTS.md, carries a source URL.

Model identity, size, license, and release date:

- https://dev.meta.ai/models/muse-spark-open - Meta's model page: Muse Spark Open is the open-weight release of Muse Spark, positioned for coding and agentic work, with additional safety post-training.
- https://dev.meta.ai/docs/muse-spark-open - Meta's docs: self-host from a downloaded checkpoint with SGLang, vLLM, or another runtime, or use Meta's hosted Model API.
- https://dev.meta.ai/docs/models - Meta's model family page: Muse Glimmer is open-weight and runs on your own hardware.
- https://huggingface.co/collections/meta-models/muse-spark-open - Hugging Face collection: 816B parameters, 42B active, BF16 and NVFP4 weights, updated Oct 15.
- https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B - model repo: Muse Model License, release date October 15, 2026, gated download.

Recommended Mac hardware:

- https://dev.meta.ai/docs/cookbook/muse-spark-open-mac - Meta's official Mac cookbook: two Mac Studios with M5 Ultra and 512 GB unified memory each, mlx-lm across Thunderbolt-linked Mac Studios, about 4 hours to set up.
- https://www.pine-and-birch.com/blog/muse-spark-open-mac-studio-local-ai - third-party recap: two Mac Studios, M5 Ultra, 512 GB each (or four with 256 GB), macOS 26.2+, MLX 0.30.1+, direct Thunderbolt cable.
- https://www.strataintelligence.co/resources/run-ai-locally-on-mac - third-party recap: about a terabyte of memory needed, same two recommended setups, Thunderbolt 5 pairing.
- https://unifiedmem.dev/blog/muse-spark-open-on-mac/ - day-one MLX, oMLX and llama.cpp support; what 16-64 GB Macs can and cannot do.
- https://www.logeshwaran.org/2026/10/meta-muse-spark-open-run-locally-aws.html - memory vs speed sizing table (total parameters drive memory, active parameters drive speed), plus Claude Code and OpenCode setup notes.

During execution, every source above gets fetched in full and re-verified, and any new claim gets its own URL before it goes into RESULTS.md.
