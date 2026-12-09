# HARNESS: front ends for the local model

Audience: local-model operators. The model server from SETUP.md exposes a local endpoint; this file connects a front end to it. Two paths: CLI (Claude Code or OpenCode) and GUI (LM Studio, Jan, Open WebUI). Written December 8, 2026; sources cited per claim.

## Which one for whom

- Comfortable in a terminal: Claude Code against the local endpoint (path A). It is a familiar tool, and routing it to a local model is a documented setup.
- Prefers an app: LM Studio or Jan (path B).
- Wants to share the server with colleagues later: Open WebUI (path B, browser-based, multi-user).

## Path A: Claude Code (CLI) against the local model

1. Serve the model with an Anthropic-Messages-compatible or OpenAI-compatible local server. Options with official or documented Claude Code support:
   - vLLM, which ships an official Claude Code integration for "fully local/private coding assistance": https://docs.vllm.ai/en/latest/serving/integrations/claude_code/
   - Ollama (v0.14.0+, Anthropic Messages API compatible since January 16, 2026): https://ollama.com/blog/claude
   - LM Studio's local server (Anthropic-compatible /v1/messages): https://lmstudio.ai/docs/integrations/claude-code
   - llama.cpp's llama-server, or MLX servers such as optiq: https://vdf.ai/blog/claude-code-local-llm-setup , https://mlx-optiq.com/docs/integrations/claude-code
   - If the server only speaks OpenAI's API, put LiteLLM or claude-code-router in between as translator: https://dev.to/gjstoychev/claude-code-on-local-models-what-it-takes-12l7 , https://github.com/musistudio/claude-code-router
2. Point Claude Code at it with the base URL and a dummy token, per Anthropic's env-var docs: https://code.claude.com/docs/en/env-vars

   ANTHROPIC_BASE_URL=http://localhost:<port> and ANTHROPIC_AUTH_TOKEN set to any non-empty value, then run claude. The vLLM guide shows the exact pattern: https://docs.vllm.ai/en/latest/serving/integrations/claude_code/

3. Lock down egress before real work. By default Claude Code makes telemetry, error-reporting, and update-check calls. Set:
   - CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1, documented for air-gapped and strict-egress machines: https://www.turboai.dev/docs/claude-code/env-vars/CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC and https://code.claude.com/docs/en/data-usage
   - DISABLE_TELEMETRY=1: https://ghuneim.us/blog/disabling-claude-code-telemetry/
   - Persist both in ~/.claude/settings.json per the same sources, then verify with a network monitor (for example Little Snitch or lsof) that no connections leave the machine while Claude Code runs. This verification step is a hard requirement for the deployment security requirements; do not skip it.
4. Terms caveat: Anthropic's gateway docs say it does not endorse or support routing Claude Code to non-Claude models, and use remains governed by Anthropic's terms: https://code.claude.com/docs/en/llm-gateway and https://code.claude.com/docs/en/legal-and-compliance . The open clarification request: https://github.com/anthropics/claude-code/issues/5577 . If counsel objects, switch to OpenCode (open source, built for any provider): it needs no Anthropic anything.
5. Model requirements for a good Claude Code experience: reliable tool calling and a context window of 64K or more: https://vdf.ai/blog/claude-code-local-llm-setup . Muse Spark Open at xhigh reasoning effort is Meta's recommended configuration for agentic coding: https://lmstudio.ai/models/muse-spark-open

## Path B: GUI front ends

All three run with no internet connection after setup: https://llmconfigurator.com/en/blog/open-webui-vs-lm-studio-vs-jan

- LM Studio: polished desktop app, model browser, chat, and a built-in local server; uses MLX on Apple Silicon: https://inferenceacademy.com/learn/runtimes/desktop-apps-and-os-setup . Its Claude Code integration doubles as proof it can front the local model: https://lmstudio.ai/docs/integrations/claude-code
- Jan: open-source (Apache 2.0), offline-first, "everything stays on your device": https://docs.openwebui.com/alternatives/jan/
- Open WebUI: self-hosted browser UI, multi-user, "built to run entirely offline," works with Ollama and OpenAI-compatible endpoints: https://docs.openwebui.com/

Setup shape for all three: start the model server from SETUP.md, add it as a local/OpenAI-compatible endpoint in the app, disable any cloud sync or telemetry toggles in the app settings, and confirm with a network monitor.

## Verification

- [ ] A real coding task completed end to end through the chosen front end against the local model
- [ ] Network monitor shows zero egress during a session (path A: after CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 and DISABLE_TELEMETRY=1)
- [ ] Terms review done if using Claude Code (path A step 4)
