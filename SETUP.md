# SETUP: Muse Spark Open on two Mac Studios

Audience: local-model operators. Assumes the recommended path from RESULTS.md: two Mac Studios, M5 Ultra, 512 GB unified memory each, fully local. Written December 8, 2026; every step's source is cited. Where a step says "use the cookbook's command," copy it from Meta's official guide rather than retyping from memory: https://dev.meta.ai/docs/cookbook/muse-spark-open-mac

## 0. Bill of materials (about $45-46k before tax)

- 2x Mac Studio, M5 Ultra, 512 GB unified memory. From $22,299 each (1 TB SSD): https://www.techradar.com/pro/apple-will-now-sell-you-a-mac-studio-with-512gb-of-ram-but-itll-cost-you-as-much-as-a-good-sized-family-car . Apple's store: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-2tb-storage
- 2x Thunderbolt 5 cables (one per direction is recommended in third-party cluster writeups; Apple's measured runs used RDMA over Thunderbolt 5): https://getrigbase.com/builds/2x-mac-studio-m5-ultra-rdma-cluster/
- Disk space for the checkpoint on each Mac (hundreds of GB for the NVFP4 weights): https://dev.meta.ai/docs/cookbook/muse-spark-open-mac
- Optional: UPS for each Mac. Local inference at full tilt draws sustained power.

Alternative configs with sources are in RESULTS.md section 2 (four 256 GB Mac Studios for ~37 tok/s; one 512 GB Mac Studio with a community quant as a budget option).

## 1. Prepare both Macs (about 30 minutes)

1. Update both to macOS 26.2 or later. Requirement source: https://dev.meta.ai/docs/cookbook/muse-spark-open-mac
2. Connect the Thunderbolt 5 cable(s) directly between the two Macs (not through a hub or dock). Same source.
3. Install the current Xcode command line tools and Python, then install MLX 0.30.1 or later and mlx-lm on both Macs. Version floor source: https://dev.meta.ai/docs/cookbook/muse-spark-open-mac
4. Confirm both Macs see each other over the Thunderbolt link (they appear as high-speed network interfaces). The MLX distributed docs call this fabric JACCL; Apple's cluster writeups walk through the JACCL setup: https://explainx.ai/blog/apple-mlx-rdma-thunderbolt-5-mac-studio-m5-ultra-muse-spark-open-local-inference-2026 and https://7minai.com/news/mlx-muse-spark-open-mac-studio-cluster-rdma/

## 2. Get the model (about 1-2 hours, bandwidth-bound)

1. Accept the Muse Model License on the Hugging Face repo (gated download): https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B . Read the license first; summary and strings in RESULTS.md section 4.
2. Download the NVFP4 checkpoint. NVFP4 is what Apple benchmarked and what fits the two-Mac memory budget; BF16 (~1.6 TB) does not fit. Size discussion: https://www.logeshwaran.org/2026/10/meta-muse-spark-open-run-locally-aws.html and https://huggingface.co/collections/meta-models/muse-spark-open
3. The download is hundreds of GB; run it overnight if the connection is slow. Verify the checksums from the repo before serving.

## 3. Serve across the two Macs (about 1 hour)

1. Use Meta's cookbook commands: it launches mlx-lm across the Thunderbolt-linked Mac Studios with mlx.launch over the JACCL fabric: https://dev.meta.ai/docs/cookbook/muse-spark-open-mac
2. Prefer tensor-parallel mode if offered: Apple's measurements show tensor mode at 24.99 tok/s versus 15.74 tok/s pipeline on two Macs (8K context, batch 1): https://www.reddit.com/r/MacStudio/comments/1xanee7/what_each_mac_studio_config_can_run_locally_36_gb/
3. Verify with the benchmark tool Apple used, mlx_lm.benchmark, at 8,192 and 65,536 token contexts: https://explainx.ai/blog/apple-mlx-rdma-thunderbolt-5-mac-studio-m5-ultra-muse-spark-open-local-inference-2026
4. Expected result: roughly 16-25 tokens per second for one user, time to first token in seconds at long context. If you see far less, check that traffic is on the Thunderbolt fabric and not Wi-Fi/Ethernet: https://7minai.com/news/mlx-muse-spark-open-mac-studio-cluster-rdma/

## 4. Expose a local API for the harness

mlx-lm can serve an OpenAI-compatible endpoint on the lead Mac; point your harness at it per HARNESS.md. The serving step is part of Meta's cookbook flow: https://dev.meta.ai/docs/cookbook/muse-spark-open-mac . Keep the endpoint bound to localhost or the private LAN only; the security requirement is that nothing leaves the building.

## 5. Verification checklist

- [ ] Both Macs on macOS 26.2+, MLX 0.30.1+: https://dev.meta.ai/docs/cookbook/muse-spark-open-mac
- [ ] Checkpoint checksums verified against the Hugging Face repo
- [ ] mlx_lm.benchmark numbers in the 16-25 tok/s band on two Macs: https://www.reddit.com/r/MacStudio/comments/1xanee7/what_each_mac_studio_config_can_run_locally_36_gb/
- [ ] Harness connected per HARNESS.md, with a real coding task completed end to end
- [ ] Network monitor confirms no traffic leaves the machine except package installs (see HARNESS.md for the Claude Code egress settings)
- [ ] Optional, if design work matters: run BenchCAD 2.0 or CADGenBench against the local model as an acceptance test: https://benchcad.com/blog/benchcad-2 , https://github.com/huggingface/cadgenbench

## Troubleshooting pointers

- Model will not load on one Mac: expected. Meta's own guide is blunt that the model does not fit in one Mac's memory: https://www.pine-and-birch.com/blog/muse-spark-open-mac-studio-local-ai
- Slow generation: check Thunderbolt link, tensor vs pipeline mode, and context length. KV cache grows with context; Apple measured at 8K: https://explainx.ai/blog/apple-mlx-rdma-thunderbolt-5-mac-studio-m5-ultra-muse-spark-open-local-inference-2026
- Setup time budget: Meta says about 4 hours total: https://dev.meta.ai/docs/cookbook/muse-spark-open-mac
