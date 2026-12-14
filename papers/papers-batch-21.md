---
title: "papers batch 21"
date: 2026-12-14 19:25:56
tags: ["papers"]
author: "julyfun.m5air"
os: "Darwin julyfundeMacBook-Air.local 27.0.0 Darwin Kernel Version 27.0.0: Tue Aug 11 21:02:59 PDT 2026; root:xnu-13432.1.9~1/RELEASE_ARM64_T8142 arm64"
assume-you-know: [computer]
confidence: 2
---

## Mem-TTT (165)

mingzhe ye(sjtu), sharpa | https://www.alphaxiv.org/pdf/2611.35793

首先，它 vlm 和 ae 是独立的 ttt 层，然后这个 fast loss 不变，slow loss 是重建 loss（重建输入）[1].

其次，它把 ttt 每个 4 步的输出作为输入给 "long-TTT"，slow loss 仍然是重建输入.

RMBench 上分数很高.

- [1] slow loss: robottt 则是 BC loss.
