---
title: "cfg-rl"
date: 2025-01-01 16:50:51
tags: ["papers", "models"]
author: "julyfun.m5air"
os: "Darwin julyfundeMacBook-Air.local 27.0.0 Darwin Kernel Version 27.0.0: Tue Aug 11 21:02:59 PDT 2026; root:xnu-13432.1.9~1/RELEASE_ARM64_T8142 arm64"
assume-you-know: [computer]
confidence: 2
---

- **[DSRL](https://arxiv.org/abs/2506.15799)**：`actor: state → noise`，冻结 diffusion policy，用 SAC 做 TD-learning.
- **[CFGRL](https://arxiv.org/abs/2505.23458)**：IQL 训练 critic Q&V，然后离线给动作打标，训练时 advantage-conditioned 随机丢弃标签，推理时再 cfg.
