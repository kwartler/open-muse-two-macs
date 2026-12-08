# Results: Open Muse (Muse Spark Open) on Two Macs vs Claude, Tracks A and B

Research executed December 8, 2026. Every claim carries its source URL. Aggregator numbers that disagree are flagged rather than averaged. Benchmark priority per Ted: coding, design, science.

## One-paragraph answer

Muse Spark Open is a real frontier-class open-weight model: on coding it lands near Claude Sonnet 5 (SWE-bench Verified 84.3% vs 85.2%) and clearly behind Claude Opus 5 (96.0%), and the same shape holds in science (GPQA Diamond 88.6% vs Sonnet 5's 88.9-91.1% and Opus 5's 93.4%). It runs on two M5 Ultra Mac Studios with 512 GB each at about 16-25 tokens per second (Apple's own measurements), and that two-Mac setup costs roughly $45k, inside the ~$50k budget. At ~$20k, the full 816B model does not fit any sane build; the right move there is a single-GPU workstation running a smaller top open-weight model (gpt-oss-120b class) at much higher speed. Machine-design benchmarks exist (BenchCAD 2.0, CADGenBench, others), but neither Meta nor Anthropic publishes scores on them. The Muse Model License permits single-user commercial use with attribution strings. Claude Code can be the harness against the local model, with caveats on egress and Anthropic's terms.

## 1. Benchmark comparison (coding, design, science)

The Claude comparison models are the current frontier pair, Claude Opus 5 (released July 24, 2026) and Claude Sonnet 5. These numbers are a capability reference only: nothing may leave the friend's hardware, so Claude itself is not deployable.

### Coding (first priority)

| Benchmark | Muse Spark Open | Claude Sonnet 5 | Claude Opus 5 | Source type |
| --- | --- | --- | --- | --- |
| SWE-bench Verified | 84.3% | 85.2% | 96.0% | Aggregator (see notes) |
| Terminal-Bench 2.1 | 76.4% | not found | not found | Aggregator, 25 reports |
| Terminal-Bench 4.0 (newer, harder) | 8.1% | not found | not found | Artificial Analysis via ARMES |

Notes and caveats:

- Muse Spark Open SWE-bench Verified 84.3%: https://modelcomp.vercel.app/model/muse-spark-open/ (3 reports cite this figure) and https://ai.miraheze.org/wiki/Muse_Spark_Open . benchgap lists 83.6% as an estimate (https://benchgap.net/model/muse-spark-open). Aggregator-sourced; Meta's own evaluation methodology is at https://research.meta.ai/static/muse-spark-open-evaluation-methodology .
- Claude Opus 5 SWE-bench Verified 96.0% is the highest measured score on benchgap's board as of Dec 6, 2026: https://benchgap.net/b/swe-bench-verified/current . Claude Sonnet 5 85.2%: https://frontier.warpcore.app/m/muse-spark-open and https://modelcomp.vercel.app/model/claude-sonnet-5/ . A different aggregator (superindex) puts "Claude Opus 4.7" at 83.5% in independent runs (https://superindex.app/benchmarks/swe-bench-verified/); boards disagree on versions and scaffolds, so treat exact points as approximate. The ranking (Opus 5 ahead of Muse near Sonnet 5) is consistent across boards.
- Terminal-Bench 2.1 76.4%: https://modelcomp.vercel.app/model/muse-spark-open/ (25 reports). Terminal-Bench 4.0 8.1%: https://armes.ai/docs/models/meta/muse-spark-open (Artificial Analysis data, synced Dec 8, 2026). Terminal-Bench 4.0 is a newer, much harder suite; low absolute numbers are normal.
- Meta-reported launch benchmarks (xhigh reasoning effort) are mirrored at https://lmstudio.ai/models/muse-spark-open .

Read: for coding, Muse Spark Open is roughly Sonnet-5-class and well behind Opus 5. For a single local coding assistant that is a strong result; nothing else open-weight and locally runnable beats it by much except very large MoEs that need far more hardware (see Track B).

### Design / machine design (second priority)

Benchmarks for machine and engineering design do exist, all recent and mostly academic:

- BenchCAD 2.0 (Oct 12, 2026): real-world hardware engineering tasks, 3D parts and assemblies from engineering drawings, PCB connectivity recovery: https://benchcad.com/blog/benchcad-2
- CADGenBench (Hugging Face): correct 3D mechanical parts from engineering drawings, plus STEP editing: https://github.com/huggingface/cadgenbench
- CADAgentBench: agentic mechanical part development with physics: https://cadagentbench.github.io/
- CAD-bench: functional CAD generation checked by execution: https://cdn.jsdelivr.net/gh/CAD-bench/cad-bench@main/paper/main.pdf
- PySWBench (Nov 30, 2026): native CAD generation with agentic evaluation: https://arxiv.org/html/2611.40526v1
- CADTests / CADTestBench: test-based text-to-CAD: https://dimitrismallis.github.io/cadtests/

Finding: neither Meta nor Anthropic publishes Muse Spark Open, Opus 5, or Sonnet 5 scores on any of these. No ranking of frontier chat models on machine design exists today. If the friend's design work matters, the practical path is to run one of these benchmarks (BenchCAD 2.0 or CADGenBench are the most usable) against his local Muse deployment as part of acceptance testing. That is flagged in SETUP.md as an optional verification step.

### Science (third priority)

| Benchmark | Muse Spark Open | Claude Sonnet 5 | Claude Opus 5 | Source |
| --- | --- | --- | --- | --- |
| GPQA Diamond | 88.6% (Epoch AI run) | 88.9% (Vals AI) / 91.1% (ModelComp) | 93.4% (Vals AI) | see URLs |
| OTIS Mock AIME 2024-2025 | 98.1% | not found | not found | Epoch AI run |
| FrontierMath Tiers 1-3 v2 | 69.8% | not found | not found | Epoch AI run |

- Muse Spark Open GPQA Diamond 88.6% +/- 1.9, FrontierMath Tiers 1-3 69.8%, OTIS Mock AIME 98.1%: Epoch AI runs via https://llmtierlist.com/models/meta-muse-spark-open and https://www.benchmarkalmanac.com/models/muse-spark-open/
- Claude Opus 5 93.4% and Sonnet 5 88.9% GPQA Diamond (Vals AI): https://www.gradually.ai/en/llm-comparison/claude-opus-5-vs-claude-sonnet-5/ . Sonnet 5 at 91.1% (24 reports): https://modelcomp.vercel.app/model/claude-sonnet-5/ . The two Sonnet figures come from different boards; both sit near Muse's 88.6%.
- GPQA Diamond field leader is around 96.8% (Gemini 4 Hydrogen): https://www.fanettiai.com/benchmarks/tests/gpqa/

Read: same shape as coding. Muse Spark Open is Sonnet-class on science, behind Opus 5, and behind the field leader.

## 2. Track A: Muse Spark Open on two Macs

### What Meta recommends

Meta's official Mac cookbook (https://dev.meta.ai/docs/cookbook/muse-spark-open-mac):

- Two Mac Studio computers with M5 Ultra and 512 GB of unified memory each, or four with 256 GB each.
- macOS 26.2 or later, MLX 0.30.1 or later, a direct Thunderbolt 5 link between every pair of Macs, disk space for the checkpoint.
- Serving harness: mlx-lm across the Thunderbolt-linked Mac Studios. Stated time to complete: about 4 hours.
- The model does not fit in one Mac's memory: https://www.pine-and-birch.com/blog/muse-spark-open-mac-studio-local-ai and https://www.strataintelligence.co/resources/run-ai-locally-on-mac

### Measured speed (Apple Machine Learning Research, October 15, 2026)

Apple's ML Research team benchmarked Muse Spark Open NVFP4 on M5 Ultra Mac Studios with MLX and RDMA over Thunderbolt 5, at 8K context, batch size 1 (one user):

- Two Macs, pipeline mode: 15.74 tok/s
- Two Macs, tensor mode: 24.99 tok/s
- Four Macs: 36.73 tok/s
- Pipeline mode stays within 2% of single-Mac speed: it buys memory, not speed. Tensor mode is 1.7-1.8x faster on two Macs and 2.6-3.1x on four.

Sources: https://7minai.com/news/mlx-muse-spark-open-mac-studio-cluster-rdma/ , https://explainx.ai/blog/apple-mlx-rdma-thunderbolt-5-mac-studio-m5-ultra-muse-spark-open-local-inference-2026 , summary thread https://www.reddit.com/r/MacStudio/comments/1xanee7/what_each_mac_studio_config_can_run_locally_36_gb/

Single-Mac fallback: Hugging Face's launch post reported a Mac Studio M3 Ultra 512 GB running a community 3.x-bit quant (369.5 GB) at about 21 tok/s: https://llmcheck.net/blog/muse-spark-open-mac/ . That is an aggressive quantization with quality loss, not Meta's recipe.

### Cost at Apple retail (December 2026)

- Mac Studio M5 Ultra, 512 GB unified memory: from $22,299 (1 TB SSD): https://www.techradar.com/pro/apple-will-now-sell-you-a-mac-studio-with-512gb-of-ram-but-itll-cost-you-as-much-as-a-good-sized-family-car and https://videocardz.com/newz/apple-mac-studio-with-512gb-ram-now-costs-22299-memory-upgrade-alone-is-15500 . Apple's configurator shows $22,799 with 2 TB: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-2tb-storage
- Two of them: about $44,600-$45,600 before cables, tax, and AppleCare. Inside the ~$50k budget.
- The 512 GB memory upgrade alone is $15,500 over base: https://appleinsider.com/articles/26/10/28/mac-studio-m5-ultra-512gb-ram-upgrade-costs-15500-on-its-own

### Track A verdict

Feasible on Meta's recommended hardware, at roughly 16-25 tok/s for one user on two Macs (tensor mode preferred). That is usable for interactive coding assistance but noticeably slower than a cloud API. Budget fit: yes at ~$50k, no at ~$20k. The four-Mac 256 GB variant also works and reaches ~37 tok/s but costs more in machines; pricing it exactly was not done here (flagged as a follow-up).

## 3. Track B: other top open-weight models on a procured GPU server

### The key constraint: model size vs budget

- Muse Spark Open NVFP4 needs roughly 400+ GB of VRAM on a GPU server: https://genaiwiki.com/models/muse-spark-open and the size discussion at https://www.logeshwaran.org/2026/10/meta-muse-spark-open-run-locally-aws.html
- An NVIDIA RTX PRO 6000 Blackwell (96 GB) costs about $15,000-$20,000 per card in late 2026: https://enzu.com/nvidia-rtx-pro-6000.php and https://usermode.ai/self-hosted/hardware/rtx-pro-6000-workstation . Running full Muse on GPUs means 5+ of those cards ($75k+ in cards alone): over budget. A GPU server at $50k tops out around 192-288 GB of VRAM.
- Kimi K3.1 Pro, the current best open-weight coding model (68.2% Terminal-Bench 4.1, per Artificial Analysis via https://gpuwerk.com/blog/best-open-weight-coding-models/), is 2.8T parameters and needs about 1.39 TB at 4-bit: https://llmanatomy.com/model/kimi-k3.1-pro/ and https://vramcalculator.com/kimi-k3-1-pro-vram-requirements/ . Also over budget.

Conclusion: at these budgets, Track B means a smaller top open-weight model, not the full Muse.

### ~$50k build (Track B primary)

- 2-3x RTX PRO 6000 96 GB (192-288 GB VRAM) in a server or workstation chassis, roughly $40-55k all-in depending on cards and vendor. Card pricing: https://enzu.com/nvidia-rtx-pro-6000.php ; example single-card builds around $18-19k: https://usermode.ai/self-hosted/hardware/rtx-pro-6000-workstation and https://www.stratat.com/en/builds/rtx-pro-6000-blackwell-96gb-tower
- Runs: gpt-oss-120b class models with very large context and multi-user headroom, Qwen3.8-27B extremely fast, and mid-size MoEs that do not fit on one card.
- Honest comparison with Track A at the same money: two Mac Studios run the full frontier Muse Spark Open slowly (~25 tok/s); a 2-3 card GPU rig runs smaller models much faster (gpt-oss-120b class at 150+ tok/s; single-card measurement 171 tok/s at https://www.stratat.com/en/builds/rtx-pro-6000-blackwell-96gb-tower and ~150 tok/s at https://usermode.ai/self-hosted/hardware/rtx-pro-6000-workstation).

### ~$20k build (low-cost rig)

- One RTX PRO 6000 96 GB workstation, built, about $18-19k: https://usermode.ai/self-hosted/hardware/rtx-pro-6000-workstation . gpt-oss-120b runs at about 150 tok/s on it.
- Alternative: one Mac Studio M5 Ultra 512 GB at $22,299 (just over $20k) running the community quant of full Muse at ~21 tok/s, with the quality caveat: https://llmcheck.net/blog/muse-spark-open-mac/ . Slower and degraded, but it is the full model.
- Smaller strong candidates that fit easily: Qwen3.8 27B (Apache 2.0, ~17 GB, the most-downloaded open model right now: https://avenvote.com/open-weight), gpt-oss-120b (one 80-96 GB card: https://deploygpu.ai/models/open-coding-models), Muse Glimmer 30B (Apache 2.0, Meta's smaller open Muse: https://nrzvs.com/en/ai/open and https://dev.meta.ai/docs/models), Devstral Small 2 (~26 GB: https://deploygpu.ai/models/open-coding-models).

### Track B recommendation

- If the friend wants the best model and can spend ~$50k: Track A (two Mac Studios) is the only way at this budget to run the full 816B Muse. That is the recommendation.
- If speed matters more than peak quality, or the budget is ~$20k: one RTX PRO 6000 workstation with gpt-oss-120b (Apache 2.0) or Qwen3.8-27B, at 5-8x the tokens per second, is the better daily driver, at a real quality cost versus Muse on coding.

## 4. License review (possibly commercial, single user)

Muse Model License, version "Muse Spark Open", October 15, 2026. Full text: https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B (mirror: https://huggingface.co/unsloth/Muse-Spark-Open-816B-A42B-GGUF/raw/main/LICENSE.md).

From secondary readings of the full text:

- Core grant is MIT-like: free of charge, rights to use, copy, modify, fine-tune, distill, merge, distribute and sell: https://musesparkopen.app/guide/license/ and https://aiwiki.ai/wiki/muse_spark_open
- Strings: copies and derivatives must keep the copyright notice, license and usage policy; products built on it must display "Built with Muse Spark Open" in an allowed location: https://aiwiki.ai/wiki/muse_spark_open
- A revenue clause targets model resellers: if a licensee or its affiliates offer AI models to third parties via API and combined gross revenue exceeds US$20 million in any 12-month period, additional conditions apply: https://aimagazine.ca/ai-policy-in-canada/muse-model-license-canada/
- One reader could not reach the official Meta repo (401) and read a mirror instead: https://www.dplouffe.ca/2026/10/17/muse-spark-open-license-startup/ . A line-by-line reading is at https://undeniableprogress.com/free-to-use-sell-and-distill-with-strings-attached-metas-muse-spark-open-license-read-line-by-line/

Verdict for the friend: single-user commercial use is permitted. The strings that apply to him are the usage policy and, only if he ships a product built on it, the "Built with Muse Spark Open" attribution. The $20M API-reseller clause is irrelevant to his use. This is a summary of secondary sources, not legal advice; he should read the full license text before production use.

Track B licenses are cleaner: gpt-oss-120b, Qwen3.8 27B and Muse Glimmer 30B are Apache 2.0: https://avenvote.com/open-weight and https://nrzvs.com/en/ai/open . Kimi K3.1 Pro has its own license: https://vramcalculator.com/kimi-k3-1-pro-vram-requirements/

Claude Code as harness: Anthropic's gateway docs say Anthropic does not endorse or support routing Claude Code to non-Claude models, and use remains governed by Anthropic's terms: https://code.claude.com/docs/en/llm-gateway and https://code.claude.com/docs/en/legal-and-compliance . An open clarification request on ANTHROPIC_BASE_URL with custom models: https://github.com/anthropics/claude-code/issues/5577 . If his counsel reads the terms as blocking, use OpenCode or Aider instead; both are open source and fully local.

## 5. Harness (CLI and GUI paths)

Verified December 8, 2026. Full detail and setup in HARNESS.md.

- CLI path: Claude Code honors ANTHROPIC_BASE_URL (https://code.claude.com/docs/en/env-vars) and works against local vLLM (official integration: https://docs.vllm.ai/en/latest/serving/integrations/claude_code/), Ollama (Anthropic API compatible since v0.14.0: https://ollama.com/blog/claude), LM Studio (https://lmstudio.ai/docs/integrations/claude-code) and llama.cpp servers. Egress caveat: set CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 and DISABLE_TELEMETRY=1 (https://www.turboai.dev/docs/claude-code/env-vars/CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC , https://code.claude.com/docs/en/data-usage), then verify with a network monitor.
- GUI path: LM Studio (polished desktop GUI, no internet required), Jan (open source, offline-first), Open WebUI (browser, multi-user, runs entirely offline): https://llmconfigurator.com/en/blog/open-webui-vs-lm-studio-vs-jan , https://docs.openwebui.com/ , https://docs.openwebui.com/alternatives/jan/ , https://inferenceacademy.com/blog/ollama-vs-lm-studio-vs-jan
- Recommendation by user type: terminal-comfortable developer: Claude Code (or OpenCode). GUI user: LM Studio or Jan. Shared server later: Open WebUI.

## Caveats and what would change the recommendation

- Benchmark numbers are aggregator-sourced and boards disagree on scaffolds and versions; the rankings are stable, the exact points are not. Meta's headline agentic numbers come partly from Meta-authored suites: https://armes.ai/docs/models/meta/muse-spark-open
- No machine-design benchmark scores exist for any of these models; if design is decisive, budget a day to run BenchCAD 2.0 or CADGenBench locally against the chosen setup.
- Apple silicon and GPU prices moved sharply this quarter (memory shortage); reprice before purchase.
- If Anthropic's terms read as blocking Claude Code with non-Anthropic models, the OpenCode/Aider path costs nothing to switch to.
