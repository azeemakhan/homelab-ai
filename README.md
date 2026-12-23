# Homelab AI

Self-hosted LLM stack (Ollama + Open WebUI) on a Proxmox VM.

## CPU baseline (8 vCPU, Ryzen 9 9950X, no GPU)

| Model | Size | Eval rate |
|---|---|---|
| llama3.2:3b | 2.0 GB | 26.93 tok/s |
| qwen3:8b | 5.2 GB | 11.25 tok/s |

## Lessons learned

- **Irrelevant replies:** a 3B model answered "hello" by talking
  about calendars. Cause: 16 built-in tool definitions were
  enabled. Disabling them fixed it.
- **Slow replies:** a simple qwen3:8b reply dropped from about
  20s to 3s (near instant once loaded) after disabling built-in
  tools and thinking mode.
- **Backups:** models live on a separate disk excluded from
  backups, since they can be downloaded again.
