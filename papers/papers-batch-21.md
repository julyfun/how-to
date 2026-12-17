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

首先，它有两种 ttt 层，slow loss 一个重建 vlm token 一个重建 action token[1]，然后这个 fast loss 不变.

其次，它把 ttt 每个 4 步的输出作为输入给 "long-TTT"，slow loss 仍然是重建输入.

robottt 是 hidden states 的 `x += ttt(x)`，但本文是 concat 之类的而且 pi05 和 gr00t 还不一样，而且它不是每一层的，而是用首层 vision token 和 action token.

RMBench 上分数很高. demo 是灵巧手 pick and place，有一个擦盘子能收回还不错.

- [1] slow loss: robottt 则是 BC loss.

### Ora (166)

UCB, haoru xue, guanya shi | https://ora-omni.github.io/

无 FM 的 VLA. Qwen3.5-9B backbone, 12.6M action decoder，利用 VLM 的 reasoning 能力.

利用这个架构，做了 Dr.GRPO，显著提升了 abc sim task 上的成功率.

无 zero-shot 或 CE.

## XL-VLA (167)

ucsd, guangqi jiang, xueyan zou |

Cross-Hand Latent Representation | https://xl-vla.github.io/
