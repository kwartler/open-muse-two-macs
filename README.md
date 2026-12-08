# open-muse-two-macs

Research for running Meta's Muse Spark Open ("open muse") on two Macs, how it compares to Claude Opus and Sonnet, and how to drive it from a Claude-Code-style harness. Prepared for Ted Kwartler and a friend. Fully local requirement, possibly commercial single-user use, budgets ~$50k and ~$20k.

## Status

Research executed December 8, 2026. Headline: two M5 Ultra Mac Studios (512 GB each, ~$45k) run the full model at 16-25 tok/s; on benchmarks Muse Spark Open sits near Claude Sonnet 5 and behind Claude Opus 5. At ~$20k, run a smaller open-weight model on one GPU workstation instead.

## Files

- RESEARCH_PLAN.md: the approved plan, questions, method, and decisions.
- RESULTS.md: benchmark comparison (coding, design, science), Track A feasibility, Track B sizing at $50k and $20k, license review, harness findings. Every claim carries a source URL.
- SETUP.md: step-by-step build and serve instructions for the two-Mac setup.
- HARNESS.md: front-end setup, CLI (Claude Code, OpenCode) and GUI (LM Studio, Jan, Open WebUI), fully local.
