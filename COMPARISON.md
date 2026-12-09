# Comparison table: gpt-oss-120b vs Muse Spark Open vs Claude Sonnet 5 vs Claude Opus 5

Prepared December 8, 2026. Same sources as RESULTS.md; gpt-oss-120b ("OSS") numbers added from OpenAI's model card. The Claude models are a capability and cost reference only: they cannot run on the target hardware, so they are not deployable for this use case.

## Benchmarks

| Benchmark | gpt-oss-120b (open, Apache 2.0) | Muse Spark Open (open) | **Claude Sonnet 5 (public cloud, for comparison only)** | **Claude Opus 5 (public cloud, for comparison only)** |
| --- | --- | --- | --- | --- |
| SWE-bench Verified (coding) | 62.4% | 84.3% | 85.2% | 96.0% |
| Terminal-Bench 2.1 (coding) | not found | 76.4% | not found | not found |
| GPQA Diamond (science) | 80.1% | 88.6% | 88.9-91.1% | 93.4% |
| AIME (math) | 97.9% (AIME 2025, with tools) | 98.1% (OTIS mock 2024-25) | not found | not found |
| Machine design (BenchCAD 2.0, CADGenBench, others) | no published scores | no published scores | no published scores | no published scores |

Sources:

- gpt-oss-120b SWE-bench Verified 62.4% and GPQA Diamond 80.1% (high reasoning, no tools), AIME 2025 97.9% with tools: OpenAI model card, https://openai.com/index/gpt-oss-model-card/ and https://cdn.openai.com/pdf/419b6906-9da6-406c-a19d-1bb078ac7637/oai%5Fgpt-oss%5Fmodel%5Fcard.pdf ; corroborated at https://frontierlog.ai/model/gpt-oss-120b and https://local-ai.net/models/gpt-oss-120b/
- Muse Spark Open, Sonnet 5 and Opus 5 figures: RESULTS.md section 1, aggregator-sourced; rankings stable across boards, exact points vary. "not found" means no located published score, not a zero.

Read: gpt-oss-120b is a full generation behind Muse Spark Open on coding and science (62.4% vs 84.3% SWE-bench Verified). It is the fallback for the ~$20k build, not a peer of Muse. Design has no measured ranking for anyone.

## Costs, like-for-like

One-time hardware for the local models vs pay-per-token API for Claude. Marginal cost per token on owned hardware is electricity only.

| Cost item | gpt-oss-120b | Muse Spark Open | **Claude Sonnet 5 (public cloud, for comparison only)** | **Claude Opus 5 (public cloud, for comparison only)** |
| --- | --- | --- | --- | --- |
| Runs fully local | yes | yes | no | no |
| Local hardware | 1x RTX PRO 6000 workstation, ~$18-19k | 2x Mac Studio M5 Ultra 512 GB: $22,299 x 2 = $44,598 | not possible | not possible |
| Local speed | ~150 tok/s | 16-25 tok/s | n/a | n/a |
| API price per M tokens (input / output) | self-hosted ~$0 (third-party hosted APIs exist) | self-hosted ~$0 | $2 / $10 | $5 / $25 |
| License | Apache 2.0 | Muse Model License ("Built with Muse Spark Open" if a product is shipped) | Anthropic terms | Anthropic terms |

Arithmetic shown:

- Muse rig: $22,299 x 2 = $44,598 before cables and tax; fits the ~$50k budget, not ~$20k.
- gpt-oss rig: ~$19k fits the ~$20k budget and is about 6-9x faster than the two-Mac Muse rig (150 vs 16-25 tok/s), at a real quality cost on coding (62.4% vs 84.3% SWE-bench Verified).
- API blended cost at 3 input tokens per 1 output token: Sonnet 5 = (3 x $2 + $10) / 4 = $4.00 per M tokens; Opus 5 = (3 x $5 + $25) / 4 = $10.00 per M tokens.
- Breakeven vs API (reference only, since the security requirement rules Claude out): at 8 hours/day of continuous generation the two-Mac Muse rig makes 25 tok/s x 28,800 s = 720,000 tokens/day. $44,598 / (0.72 M tokens/day x $4.00/M) = about 15,500 days (~42 years) of Sonnet 5 API use. The local rig is bought for data control, not cost savings.

Sources:

- Mac Studio M5 Ultra 512 GB from $22,299: https://www.techradar.com/pro/apple-will-now-sell-you-a-mac-studio-with-512gb-of-ram-but-itll-cost-you-as-much-as-a-good-sized-family-car and Apple's configurator ($22,799 with 2 TB): https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-2tb-storage
- RTX PRO 6000 workstation ~$18-19k and gpt-oss-120b at ~150 tok/s on it: https://usermode.ai/self-hosted/hardware/rtx-pro-6000-workstation
- Muse speed 15.7-25 tok/s on two M5 Ultra Mac Studios (Apple ML Research, Oct 15, 2026): https://7minai.com/news/mlx-muse-spark-open-mac-studio-cluster-rdma/
- Claude API prices (checked Dec 8, 2026): https://platform.claude.com/docs/en/about-claude/pricing , https://platform.claude.com/docs/en/models/sonnet-5/overview , https://platform.claude.com/docs/en/models/opus-5/overview . Note: Anthropic now lists Sonnet 5 and Opus 5 as legacy behind the 5.5 models; the benchmark set in RESULTS.md used the 5.0 pair, so the prices above match those models.
