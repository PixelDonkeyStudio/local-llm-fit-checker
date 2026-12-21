# Local LLM Fit Checker（本地大模型适配检查）

[English](README.md) | 简体中文

![Local LLM Fit Checker 演示](assets/demo.svg)

**你的显卡装得下吗？这个 GGUF 安全吗？** 面向 8–32GB 显卡用户的免费纯浏览器检查工具。

👉 **免费使用：** https://muse.ai/s/local-llm-fit-checker-pxd6xixyixxxw7axl/PLN_z1DKX4T-bwkI74iCvw22uLeRz4UsEdLZLvMxQao

## 功能

### 1. 显存适配计算
- 按参数量与量化（Q2–F16）算模型体积，含 MoE 激活参数与专家卸载到内存
- 按上下文长度、KV 精度与架构（hybrid / GQA / MHA）估 KV cache
- 含视觉投影（mmproj）开销，显卡档位 8 / 12 / 16 / 24 / 32GB
- 预设：Qwen 35B-A3B Q4、27B dense Q3/Q4、30B、14B、9B
- 绿 / 黄 / 红判定，附最大上下文与最佳量化建议

### 2. GGUF chat_template 安全扫描
粘贴 chat template，或拖入 `.gguf` 文件——**只在本地解析**（只读元数据头、不碰权重、永不上传）。

标记：URL、shell / curl / wget 命令、挖矿引用、隐藏指令、自动确认话术、凭据访问、外传模式、编码块、不可见 Unicode——附 0–100 风险分与可复制报告。

只从知名仓库下载，并与来源核对 SHA256。

## 隐私
无后端、无追踪、无上传。全部在你的浏览器里运行。

## 出品
PixelDonkeyStudio — https://pixeldonkeystudio.com

© 2026 PixelDonkeyStudio. All rights reserved.
