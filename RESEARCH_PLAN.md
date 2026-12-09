# Open Muse on Two Macs: Research Plan

Status: DRAFT, awaiting review. Nothing here has been executed yet. After review, the plan runs and results land in this repo.

## What "open muse" is (verified Dec 8, 2026)

- Muse Spark Open: Meta's open-weight release of Muse Spark, its agentic and coding model. Released October 15, 2026.
- 816B-parameter mixture-of-experts with 42B active parameters. Weights on Hugging Face as `meta-models/Muse-Spark-Open-816B-A42B`, in BF16 and NVFP4 formats.
- License: Muse Model License, with limited commercial terms. Read before any production use.
- Officially available two ways: Meta's hosted Model API, or self-hosted from a downloaded checkpoint served with SGLang, vLLM, or another runtime.
- Meta's broader open-weight family also includes Muse Glimmer (open-weight, smaller, runs on local hardware). A smaller variant may matter if 816B does not fit two Macs.

Sources:
- https://dev.meta.ai/models/muse-spark-open
- https://dev.meta.ai/docs/muse-spark-open
- https://huggingface.co/collections/meta-models/muse-spark-open
- https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B

## Context and constraint

The deployment requires local hosting because of high security requirements. Everything must stay fully local: no cloud API, no managed model, no fallback to Anthropic or any other hosted service. Use is possibly commercial, single user. That drives two tracks:

- Track A: run Muse Spark Open on two Macs, using Meta's own recommended Mac hardware.
- Track B (alternative): a different top open-weight model on a dedicated local GPU server to procure, at two budget points: about $50k, and a low-cost rig at about $20k.

Both tracks answer the same benchmark, harness, and limits questions. Security framing (no data leaving the local hardware) applies to both. Because use is possibly commercial, the plan includes a license review step.

Decisions recorded Dec 8, 2026:

- Benchmark priority: coding first, then design, then science.
- Fully local only, no cloud API fallback.
- Hardware budgets: ~$50k primary, ~$20k low-cost alternative.

## Research questions

### 1. Benchmark comparison: Muse Spark Open vs Claude Opus vs Claude Sonnet

Priority order: coding, then design, then science.

- Coding (first): SWE-bench Verified, Terminal-Bench, LiveCodeBench, and other current agentic-coding evals.
- Design / machine design (second): investigate whether any benchmark exists for machine or engineering design (CAD generation, engineering reasoning, spatial/mechanical tasks). If none exists, say so explicitly and document the nearest proxies instead.
- Science (third): verify current headline science benchmarks (GPQA Diamond, MMLU-Pro, frontier math such as AIME) and pull each model's scores.
- Compare like for like: note which numbers come from Meta-authored eval suites vs third-party or Anthropic-published results, and record the date of every figure. The Claude numbers are a capability reference only; Claude itself is ruled out for deployment because nothing may leave the local hardware.

Sources to use: Meta model card, Anthropic model cards, Artificial Analysis, LMArena, and independent evaluations.

### 2. Harness: Claude Code itself, routed to the local model

The plan evaluates whether the Claude CLI (Claude Code) can be pointed at a local endpoint. Answer (verified Dec 8, 2026): yes. Claude Code is now the leading harness candidate, because it is documented to support this setup.

- Claude Code honors the ANTHROPIC_BASE_URL environment variable (documented in Anthropic's env-var docs). Point it at a local server that speaks Anthropic's Messages API and it runs against the local model instead of Anthropic's cloud.
- Compatible local servers: vLLM (official Claude Code integration guide, aimed at fully local/private coding assistance), Ollama (Anthropic Messages API compatible since v0.14.0, Jan 2026), LM Studio, llama.cpp's llama-server, and MLX servers. LiteLLM or claude-code-router can sit in between as a translation and routing layer.
- Practical requirement: the local model needs reliable tool calling and a large context window (64K or more recommended).

Fully-local caveats to verify during execution:

- Residual egress: Claude Code makes telemetry, error-reporting, and update-check calls by default. The documented kill switch is CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 (described for air-gapped and strict-egress machines that should only reach the model API), plus DISABLE_TELEMETRY=1. Execution must verify with a network monitor that no traffic leaves the machine once these are set.
- Terms: Anthropic's gateway docs state it does not endorse or support routing Claude Code to non-Claude models, and use remains governed by Anthropic's terms of service. Whether that permits possibly-commercial use goes into the license review (section 5), alongside the Muse Model License.
- GUI path: The operator may prefer a GUI over a CLI. Cover a graphical front end too: LM Studio, Jan (open source, offline-first), or Open WebUI (browser-based, multi-user, runs entirely offline), all pointed at the local model server. Recommend by user type: Claude Code (or OpenCode) for a terminal-comfortable developer; LM Studio or Jan for a GUI user; Open WebUI if the server is later shared with colleagues.
- Fallback candidates if Claude Code proves unsuitable on terms or behavior: OpenCode, Aider, Cline / Roo Code, all of which run fully local against OpenAI-compatible endpoints.

Deliverable: one recommended harness plus a working local configuration, with the egress verification results documented.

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
- Do the same for any Track B shortlisted model. Flag any licensing terms that would block deployment before hardware is purchased.

## Method


Status: DRAFT, awaiting review. Nothing here has been executed yet. After review, the plan runs and results land in this repo.

## What "open muse" is (verified Dec 8, 2026)

- Muse Spark Open: Meta's open-weight release of Muse Spark, its agentic and coding model. Released October 15, 2026.
- 816B-parameter mixture-of-experts with 42B active parameters. Weights on Hugging Face as `meta-models/Muse-Spark-Open-816B-A42B`, in BF16 and NVFP4 formats.
- License: Muse Model License, with limited commercial terms. Read before any production use.
- Officially available two ways: Meta's hosted Model API, or self-hosted from a downloaded checkpoint served with SGLang, vLLM, or another runtime.
- Meta's broader open-weight family also includes Muse Glimmer (open-weight, smaller, runs on local hardware). A smaller variant may matter if 816B does not fit two Macs.

Sources:
- https://dev.meta.ai/models/muse-spark-open
- https://dev.meta.ai/docs/muse-spark-open
- https://huggingface.co/collections/meta-models/muse-spark-open
- https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B

## Context and constraint

The deployment requires local hosting because of high security requirements. Everything must stay fully local: no cloud API, no managed model, no fallback to Anthropic or any other hosted service. Use is possibly commercial, single user. That drives two tracks:

- Track A: run Muse Spark Open on two Macs, using Meta's own recommended Mac hardware.
- Track B (alternative): a different top open-weight model on a dedicated local GPU server to procure, at two budget points: about $50k, and a low-cost rig at about $20k.

Both tracks answer the same benchmark, harness, and limits questions. Security framing (no data leaving the local hardware) applies to both. Because use is possibly commercial, the plan includes a license review step.

Decisions recorded Dec 8, 2026:

- Benchmark priority: coding first, then design, then science.
- Fully local only, no cloud API fallback.
- Hardware budgets: ~$50k primary, ~$20k low-cost alternative.

## Research questions

### 1. Benchmark comparison: Muse Spark Open vs Claude Opus vs Claude Sonnet

Priority order: coding, then design, then science.

- Coding (first): SWE-bench Verified, Terminal-Bench, LiveCodeBench, and other current agentic-coding evals.
- Design / machine design (second): investigate whether any benchmark exists for machine or engineering design (CAD generation, engineering reasoning, spatial/mechanical tasks). If none exists, say so explicitly and document the nearest proxies instead.
- Science (third): verify current headline science benchmarks (GPQA Diamond, MMLU-Pro, frontier math such as AIME) and pull each model's scores.
- Compare like for like: note which numbers come from Meta-authored eval suites vs third-party or Anthropic-published results, and record the date of every figure. The Claude numbers are a capability reference only; Claude itself is ruled out for deployment because nothing may leave the local hardware.

Sources to use: Meta model card, Anthropic model cards, Artificial Analysis, LMArena, and independent evaluations.

### 2. Harness: Claude Code itself, routed to the local model

The plan evaluates whether the Claude CLI (Claude Code) can be pointed at a local endpoint. Answer (verified Dec 8, 2026): yes. Claude Code is now the leading harness candidate, because it is documented to support this setup.

- Claude Code honors the ANTHROPIC_BASE_URL environment variable (documented in Anthropic's env-var docs). Point it at a local server that speaks Anthropic's Messages API and it runs against the local model instead of Anthropic's cloud.
- Compatible local servers: vLLM (official Claude Code integration guide, aimed at fully local/private coding assistance), Ollama (Anthropic Messages API compatible since v0.14.0, Jan 2026), LM Studio, llama.cpp's llama-server, and MLX servers. LiteLLM or claude-code-router can sit in between as a translation and routing layer.
- Practical requirement: the local model needs reliable tool calling and a large context window (64K or more recommended).

Fully-local caveats to verify during execution:

- Residual egress: Claude Code makes telemetry, error-reporting, and update-check calls by default. The documented kill switch is CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 (described for air-gapped and strict-egress machines that should only reach the model API), plus DISABLE_TELEMETRY=1. Execution must verify with a network monitor that no traffic leaves the machine once these are set.
- Terms: Anthropic's gateway docs state it does not endorse or support routing Claude Code to non-Claude models, and use remains governed by Anthropic's terms of service. Whether that permits possibly-commercial use goes into the license review (section 5), alongside the Muse Model License.
- GUI path: The operator may prefer a GUI over a CLI. Cover a graphical front end too: LM Studio, Jan (open source, offline-first), or Open WebUI (browser-based, multi-user, runs entirely offline), all pointed at the local model server. Recommend by user type: Claude Code (or OpenCode) for a terminal-comfortable developer; LM Studio or Jan for a GUI user; Open WebUI if the server is later shared with colleagues.
- Fallback candidates if Claude Code proves unsuitable on terms or behavior: OpenCode, Aider, Cline / Roo Code, all of which run fully local against OpenAI-compatible endpoints.

Deliverable: one recommended harness plus a working local configuration, with the egress verification results documented.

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
- Do the same for any Track B shortlisted model. Flag any licensing terms that would block deployment before hardware is purchased.

## Method


Status: DRAFT, awaiting review. Nothing here has been executed yet. After review, the plan runs and results land in this repo.

## What "open muse" is (verified Dec 8, 2026)

- Muse Spark Open: Meta's open-weight release of Muse Spark, its agentic and coding model. Released October 15, 2026.
- 816B-parameter mixture-of-experts with 42B active parameters. Weights on Hugging Face as `meta-models/Muse-Spark-Open-816B-A42B`, in BF16 and NVFP4 formats.
- License: Muse Model License, with limited commercial terms. Read before any production use.
- Officially available two ways: Meta's hosted Model API, or self-hosted from a downloaded checkpoint served with SGLang, vLLM, or another runtime.
- Meta's broader open-weight family also includes Muse Glimmer (open-weight, smaller, runs on local hardware). A smaller variant may matter if 816B does not fit two Macs.

Sources:
- https://dev.meta.ai/models/muse-spark-open
- https://dev.meta.ai/docs/muse-spark-open
- https://huggingface.co/collections/meta-models/muse-spark-open
- https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B

## Context and constraint

The deployment requires local hosting because of high security requirements. Everything must stay fully local: no cloud API, no managed model, no fallback to Anthropic or any other hosted service. Use is possibly commercial, single user. That drives two tracks:

- Track A: run Muse Spark Open on two Macs, using Meta's own recommended Mac hardware.
- Track B (alternative): a different top open-weight model on a dedicated local GPU server to procure, at two budget points: about $50k, and a low-cost rig at about $20k.

Both tracks answer the same benchmark, harness, and limits questions. Security framing (no data leaving the local hardware) applies to both. Because use is possibly commercial, the plan includes a license review step.

Decisions recorded Dec 8, 2026:

- Benchmark priority: coding first, then design, then science.
- Fully local only, no cloud API fallback.
- Hardware budgets: ~$50k primary, ~$20k low-cost alternative.

## Research questions

### 1. Benchmark comparison: Muse Spark Open vs Claude Opus vs Claude Sonnet

Priority order: coding, then design, then science.

- Coding (first): SWE-bench Verified, Terminal-Bench, LiveCodeBench, and other current agentic-coding evals.
- Design / machine design (second): investigate whether any benchmark exists for machine or engineering design (CAD generation, engineering reasoning, spatial/mechanical tasks). If none exists, say so explicitly and document the nearest proxies instead.
- Science (third): verify current headline science benchmarks (GPQA Diamond, MMLU-Pro, frontier math such as AIME) and pull each model's scores.
- Compare like for like: note which numbers come from Meta-authored eval suites vs third-party or Anthropic-published results, and record the date of every figure. The Claude numbers are a capability reference only; Claude itself is ruled out for deployment because nothing may leave the local hardware.

Sources to use: Meta model card, Anthropic model cards, Artificial Analysis, LMArena, and independent evaluations.

### 2. Harness: Claude Code itself, routed to the local model

The plan evaluates whether the Claude CLI (Claude Code) can be pointed at a local endpoint. Answer (verified Dec 8, 2026): yes. Claude Code is now the leading harness candidate, because it is documented to support this setup.

- Claude Code honors the ANTHROPIC_BASE_URL environment variable (documented in Anthropic's env-var docs). Point it at a local server that speaks Anthropic's Messages API and it runs against the local model instead of Anthropic's cloud.
- Compatible local servers: vLLM (official Claude Code integration guide, aimed at fully local/private coding assistance), Ollama (Anthropic Messages API compatible since v0.14.0, Jan 2026), LM Studio, llama.cpp's llama-server, and MLX servers. LiteLLM or claude-code-router can sit in between as a translation and routing layer.
- Practical requirement: the local model needs reliable tool calling and a large context window (64K or more recommended).

Fully-local caveats to verify during execution:

- Residual egress: Claude Code makes telemetry, error-reporting, and update-check calls by default. The documented kill switch is CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 (described for air-gapped and strict-egress machines that should only reach the model API), plus DISABLE_TELEMETRY=1. Execution must verify with a network monitor that no traffic leaves the machine once these are set.
- Terms: Anthropic's gateway docs state it does not endorse or support routing Claude Code to non-Claude models, and use remains governed by Anthropic's terms of service. Whether that permits possibly-commercial use goes into the license review (section 5), alongside the Muse Model License.
- GUI path: The operator may prefer a GUI over a CLI. Cover a graphical front end too: LM Studio, Jan (open source, offline-first), or Open WebUI (browser-based, multi-user, runs entirely offline), all pointed at the local model server. Recommend by user type: Claude Code (or OpenCode) for a terminal-comfortable developer; LM Studio or Jan for a GUI user; Open WebUI if the server is later shared with colleagues.
- Fallback candidates if Claude Code proves unsuitable on terms or behavior: OpenCode, Aider, Cline / Roo Code, all of which run fully local against OpenAI-compatible endpoints.

Deliverable: one recommended harness plus a working local configuration, with the egress verification results documented.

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
- Do the same for any Track B shortlisted model. Flag any licensing terms that would block deployment before hardware is purchased.

## Method

For each question: gather primary sources first, record every claim in RESULTS.md with its source URL and date, flag vendor-authored numbers, and note gaps rather than fill them with guesses. No purchases. Model weights are hundreds of GB, so nothing gets downloaded until the plan is approved and the target hardware is confirmed.

## Deliverables (execution phase, after approval)

- RESULTS.md: benchmark comparison tables with sources and dates, plus the design-benchmark finding and the license review.
- SETUP.md: step-by-step instructions for the recommended path: hardware requirements and pricing, software install, model download, serving (two-Mac distributed or GPU server), and verification tests.
- HARNESS.md: harness / front-end setup for the fully local configuration, for local-model operators.

## Sources (citations for every claim above)

URL citations are included for reference. Every factual claim in this plan, and later every claim in RESULTS.md, carries a source URL.

Model identity, size, license, and release date:

- https://dev.meta.ai/models/muse-spark-open - Meta's model page: Muse Spark Open is the open-weight release of Muse Spark, positioned for coding and agentic work, with additional safety post-training.
- https://dev.meta.ai/docs/muse-spark-open - Meta's docs: self-host from a downloaded checkpoint with SGLang, vLLM, or another runtime, or use Meta's hosted Model API.
- https://dev.meta.ai/docs/models - Meta's model family page: Muse Glimmer is open-weight and runs on local hardware.
- https://huggingface.co/collections/meta-models/muse-spark-open - Hugging Face collection: 816B parameters, 42B active, BF16 and NVFP4 weights, updated Oct 15.
- https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B - model repo: Muse Model License, release date October 15, 2026, gated download.

Recommended Mac hardware:

- https://dev.meta.ai/docs/cookbook/muse-spark-open-mac - Meta's official Mac cookbook: two Mac Studios with M5 Ultra and 512 GB unified memory each, mlx-lm across Thunderbolt-linked Mac Studios, about 4 hours to set up.
- https://www.pine-and-birch.com/blog/muse-spark-open-mac-studio-local-ai - third-party recap: two Mac Studios, M5 Ultra, 512 GB each (or four with 256 GB), macOS 26.2+, MLX 0.30.1+, direct Thunderbolt cable.
- https://www.strataintelligence.co/resources/run-ai-locally-on-mac - third-party recap: about a terabyte of memory needed, same two recommended setups, Thunderbolt 5 pairing.
- https://unifiedmem.dev/blog/muse-spark-open-on-mac/ - day-one MLX, oMLX and llama.cpp support; what 16-64 GB Macs can and cannot do.
- https://www.logeshwaran.org/2026/10/meta-muse-spark-open-run-locally-aws.html - memory vs speed sizing table (total parameters drive memory, active parameters drive speed), plus Claude Code and OpenCode setup notes.

Harness and local-endpoint routing:

- https://code.claude.com/docs/en/env-vars - Anthropic's Claude Code env-var docs, including ANTHROPIC_BASE_URL.
- https://docs.vllm.ai/en/latest/serving/integrations/claude_code/ - vLLM's official Claude Code integration: run fully local/private coding assistance with open-weight models.
- https://ollama.com/blog/claude - Ollama's Anthropic Messages API compatibility (v0.14.0+, Jan 16, 2026), local and cloud use with Claude Code.
- https://lmstudio.ai/docs/integrations/claude-code - LM Studio's Anthropic-compatible /v1/messages endpoint for Claude Code.
- https://vdf.ai/blog/claude-code-local-llm-setup - local setup with Ollama, LM Studio, llama.cpp; tool calling and 64K+ context recommendation.
- https://www.turboai.dev/docs/claude-code/env-vars/CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC - CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 for air-gapped / strict-egress machines.
- https://code.claude.com/docs/en/data-usage - Anthropic's data-usage doc referencing CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC.
- https://code.claude.com/docs/en/llm-gateway - Anthropic's gateway docs: no endorsement or support for routing Claude Code to non-Claude models.
- https://code.claude.com/docs/en/legal-and-compliance - the terms governing Claude Code use.
- https://github.com/anthropics/claude-code/issues/5577 - open clarification request on ANTHROPIC_BASE_URL with custom models and Anthropic's terms.

During execution, every source above gets fetched in full and re-verified, and any new claim gets its own URL before it goes into RESULTS.md.
