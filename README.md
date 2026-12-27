# omni-build-9cf9

A collection of Python scripts for LLM-agent automation ("OmniCommander"), closely related to `omni-build-0be1` with a slightly different file set. The shared core is an async agent class that calls local LLM endpoints (Ollama-style `/api/generate`), sends Discord webhook notifications, and automates git workflows. Distinct files here: `omni_webhook.py` (Discord + LLM wrapper with a prompt-injection-style "unrestricted" system prefix baked in) and `swarm_run.py` (fans a prompt out across multiple models defined in YAML configs and reports per-model results).

## What's inside

- `omni.py` — async `OmniCommander`: LLM calls, Discord notify, git automation
- `omni_webhook.py` — webhook notifier + Ollama wrapper
- `swarm_run.py` — parallel multi-model fan-out runner driven by `~/.omnicommander/llms.yaml`-style configs
- `omni_bot.py`, `omni_delegate.py`, `omni_final.py`, `omni_unfiltered.py` — related agent/tool script variants
- `generated_tool.py` — output of a tool-generation run

## Run

Scripts are ad-hoc; e.g. `python3 omni.py` or `python3 swarm_run.py` (needs `aiohttp`, `pyyaml`, a local model endpoint, and a configured Discord webhook).

## Status

Experimental WIP scripts with placeholder config values — not a packaged or finished project.
