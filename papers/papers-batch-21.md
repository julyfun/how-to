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

| 你的问题 | 结论 |
|---|---|
| 只做了一个本体吗？ | **是，公开验证的是双臂 YAM + 平行夹爪** |
| 有做 Cross-embodiment 吗？ | 没有看到跨本体训练或迁移实验 |
| 有做 Zero-shot 吗？ | 有新任务、新物体、新组合泛化 |
| 有做 Zero-shot 新本体吗？ | 没有 |
| SOTA checkpoint 用 EEF 还是 Joint？ | **Relative EEF，Rot6D** |
| Action tokenizer | FSQ，4096 vocabulary |
| Action chunk | 5 steps，每个 step 20D |
| Action tokens | 每个 chunk 5 tokens |
| 控制频率 | 30 Hz |
| RL | On-policy Dr. GRPO |
| RL 环境 | 104 个仿真任务 |
| Backbone | Qwen3.5-9B |

## XL-VLA (167)

ucsd, guangqi jiang, xueyan zou | https://www.alphaxiv.org/abs/2603.10158

Cross-Hand Latent Representation.
在一些 3-6 自由度的手上做了 codec. 架构 pi0

## SONIC (168)

UCB, zhengyi luo, yuke zhu | https://www.alphaxiv.org/abs/2511.07820

hint:  SMPL 是一种参数化的人体模型

- 贡献：大规模训练动捕 + vla
- 方法: PPO 训动捕，用了重建、token 对齐和 cycle consistency 等训练 codec; 顺便训练了一个 whole-body vla.
    - PPO actor: 输入本体感觉状态和动作指令 -> 输出的是 29 个关节的目标位置动作分布;
    - 经过 pd 和仿真;
    - loss: 随后根据机器人实际状态与参考动作之间的姿态、速度等误差计算跟踪奖励，供 PPO 更新策略
- 消融：增大 FSQ 容量能改善跟踪表现；
- 限制：高动态动作下，机器人仍可能失去平衡
