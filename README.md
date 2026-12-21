# Local LLM Fit Checker

English | [简体中文](README.zh-CN.md)

![Local LLM Fit Checker demo](assets/demo.svg)

**Will it fit on your GPU? Is that GGUF safe to run?** A free, browser-only checker for local LLM users on 8–32GB GPUs.

👉 **Use it free:** https://muse.ai/s/local-llm-fit-checker-pxd6xixyixxxw7axl/PLN_z1DKX4T-bwkI74iCvw22uLeRz4UsEdLZLvMxQao

## What it does

### 1. VRAM fit calculator
- Model size by parameters and quantization (Q2–F16), MoE active params, expert offload to system RAM
- KV cache estimate by context length, KV precision, and architecture (hybrid / GQA / MHA)
- Vision projector (mmproj) overhead, GPU sizes 8 / 12 / 16 / 24 / 32GB
- Presets: Qwen 35B-A3B Q4, 27B dense Q3/Q4, 30B, 14B, 9B
- Green / yellow / red verdict, max-context and best-quant advice

### 2. GGUF chat_template safety scanner
Paste a chat template, or drop a `.gguf` file — it is parsed **client-side only** (metadata header read locally, weights untouched, never uploaded).

It flags: URLs, shell / curl / wget commands, mining references, hidden instructions, auto-confirm language, credential access, exfiltration patterns, encoded blobs, and invisible unicode — with a 0–100 risk score and a copyable report.

**Why this exists:** a tampered GGUF can hide instructions in its `chat_template` that only fire when the model is wired to an agent with tools. The weights can be genuine and chat can look normal — the trap is in the template. Scan before you connect a downloaded model to anything with tool access. Only download from well-known repos, and verify SHA256 against the source.

## Privacy
No backend, no tracking, no uploads. Everything runs in your browser.

## By PixelDonkeyStudio
Built by [PixelDonkeyStudio](https://pixeldonkeystudio.gumroad.com/l/amyjyh) — we run a full local AI work crew on one 16GB GPU. The playbook (setup, safety checks, scripts) is the **Local Donkey Team** guide, $19 on Gumroad: https://pixeldonkeystudio.gumroad.com/l/amyjyh

© 2026 PixelDonkeyStudio. All rights reserved.
