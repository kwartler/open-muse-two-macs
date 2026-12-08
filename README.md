# open-muse-two-macs

Research for running Meta's Muse Spark Open ("open muse") on two Macs, how it compares to Claude Opus and Sonnet, and how to drive it from a Claude-Code-style harness. Prepared for Ted Kwartler and a friend. Fully local requirement, possibly commercial single-user use, budgets ~$50k and ~$20k.

## Status

Research executed December 8, 2026. Headline: two M5 Ultra Mac Studios (512 GB each, ~$45k) run the full model at 16-25 tok/s; on benchmarks Muse Spark Open sits near Claude Sonnet 5 and behind Claude Opus 5. At ~$20k, run a smaller open-weight model on one GPU workstation instead.

## Quick comparison

**Sonnet 5 and Opus 5 are public cloud models, shown for comparison only. They cannot run on local hardware.**

| Benchmark | gpt-oss-120b (open, Apache 2.0) | Muse Spark Open (open) | **Claude Sonnet 5 (public cloud, for comparison only)** | **Claude Opus 5 (public cloud, for comparison only)** |
| --- | --- | --- | --- | --- |
| SWE-bench Verified (coding) | 62.4% | 84.3% | 85.2% | 96.0% |
| Terminal-Bench 2.1 (coding) | not found | 76.4% | not found | not found |
| GPQA Diamond (science) | 80.1% | 88.6% | 88.9-91.1% | 93.4% |
| AIME (math) | 97.9% (AIME 2025, with tools) | 98.1% (OTIS mock 2024-25) | not found | not found |
| Machine design (BenchCAD 2.0, CADGenBench, others) | no published scores | no published scores | no published scores | no published scores |

| Cost item | gpt-oss-120b | Muse Spark Open | **Claude Sonnet 5 (public cloud, for comparison only)** | **Claude Opus 5 (public cloud, for comparison only)** |
| --- | --- | --- | --- | --- |
| Runs fully local | yes | yes | no | no |
| Local hardware | 1x RTX PRO 6000 workstation, ~$18-19k | 2x Mac Studio M5 Ultra 512 GB: $22,299 x 2 = $44,598 | not possible | not possible |
| Local speed | ~150 tok/s | 16-25 tok/s | n/a | n/a |
| API price per M tokens (input / output) | self-hosted ~$0 (third-party hosted APIs exist) | self-hosted ~$0 | $2 / $10 | $5 / $25 |
| License | Apache 2.0 | Muse Model License ("Built with Muse Spark Open" if he ships) | Anthropic terms | Anthropic terms |

Full arithmetic, sources and notes: COMPARISON.md. "not found" means no located published score, not a zero.

## Files

- COMPARISON.md: side-by-side benchmark and cost tables with arithmetic and sources.
- RESEARCH_PLAN.md: the approved plan, questions, method, and decisions.
- RESULTS.md: benchmark comparison (coding, design, science), Track A feasibility, Track B sizing at $50k and $20k, license review, harness findings. Every claim carries a source URL.
- SETUP.md: step-by-step build and serve instructions for the two-Mac setup.
- HARNESS.md: front-end setup, CLI (Claude Code, OpenCode) and GUI (LM Studio, Jan, Open WebUI), fully local.

