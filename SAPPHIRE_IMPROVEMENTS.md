# Sapphire Fork Improvements - ECC

Forked to customize the agent harness for local-first, privacy-preserving coding agents on MSI Windows, integrated with Sapphire's handoff system and REA agents.

## Goals
- Prefer local models (Ollama, llama-server, DeepSeek/Heretic GGUF) over remote.
- Add privacy rules: no telemetry, EXIF stripping, closed-loop prompts, no cloud fallback.
- Windows-specific skills and hooks (PowerShell, CUDA/Netron, MSI GPU).
- Skills for integrating with personal projects (Lyra music studio, handoff agent, photo-to-music).
- AgentShield enhancements for local secrets and sandboxing.

## Next steps
1. Review and prune skills for minimal local footprint.
2. Add local model routing configs.
3. Create Windows MSI setup notes.
4. Bridge with Claude Code MCP for local agents.

Created 2026-12-26.
