---
title: "papers batch 20"
date: 2026-12-02 23:03:08
tags: ["papers"]
author: "julyfun.m5air"
os: "Darwin julyfundeMacBook-Air.local 27.0.0 Darwin Kernel Version 27.0.0: Tue Aug 11 21:02:59 PDT 2026; root:xnu-13432.1.9~1/RELEASE_ARM64_T8142 arm64"
assume-you-know: [computer]
confidence: 2
---

最近我会关注模型大小...

## lingbot-touch (157)
lingbot, bing han, wei ning | https://www.alphaxiv.org/abs/2611.12806

不同传感器用不同 mlp 编码，然后输入 "Haptic Transformer"（使用其自己提出的 "Tactile-JEPA" 预训练）进行编码. 本身参数量 21.76M. demo 有转钥匙之类的还是不错的.

- 结果：接入本模块在 pi05 / lignbot-vla / dp / t-rex 上真机提点 14-25
    - 本身评估：指尖力恢复、接触中心定位、接触面积估计、未来力预测、触觉到视频帧检索
- 消融：自监督 tactile-jepa 特征比 VAE/MAE(masked ae) 特征重建更好
- future: 加入电容传感器，适配更多手

## robolab & molmospace & robotagentbench (158)

molmospaces 支持解耦后端.

## fast-rua (159)

星动纪元 (robotera)

qwen3.8-27B 写 python, sft 蒸馏 astra 轨迹并直接 GRPO. 速度很快 & 能写字
- future: 复杂规划和失败恢复可能需要更多思考; 力控、动态操作; 依赖 depth 会有噪声、遮挡、标定问题.

> 2,793 条轨迹做 SFT，把每轮推理压到一百来 token，再在 LIBERO 上做 GRPO 训三十步。整套下来 650 卡时、推理一轮不到一秒，PEAR 那边则是两万卡时以及十四五秒

例子: qwen3.8 write this:
```python
matches = robot.find("red block")
object_info = robot.measure(matches[0])
```

## cleo (160)

UCB, junyi zhang, haiwen feng | https://www.alphaxiv.org/abs/2612.07934

能颠乒乓球、打冰球和六臂叠杯子.

一种让 agent 仿真训练 policy 的框架，动机是“将推理转移到开发阶段”. 在仿真中，教师进行 OPD dagger. policy 架构用 pi05 和 qwen3.6-35B-A3B（输出 NAT 离散动作）. 支持用一个 qwen3.8-27B 做 sys2，不过论文没说哪些任务用了.

> 在 Blender 以及各种东西发力的情况下其实 Sim Data 的质量以及可以相当高以及完全可以直接用 Sim 训练在 Real 跑（这篇论文里面也展示了这一点，包括如果你的 Base Model 很好，甚至比如说不需要 Pretrain，就可以完成很不错的跨环境的泛化，这里自然就包括仿真的视觉风格）；至于 Physics，只能说只要不是重力加速度有问题，现在这个阶段什么摩擦力啥的暂时没那么重要，一般也不会出什么问题

## Neso (161)

MolinX Team | https://www.alphaxiv.org/pdf/2612.02557

> 用 pear 的数据 sft, 用进度reward来训练VLM RL, Neso-27B 在 LIBERO-Spatial仿真环境里做3个阶段的 on-policy RL后训练（树状课程学习+可验证进度 reward +分阶段上下文退火）

实际上模型是 qwen3.5-4B, 数据就是 Neso-27B 在 LIBERO-Spatial 仿真强化学习过程中生成的成功轨迹：筛选后约 1.8 万条.
输出形式为 json tool-call.

## FAR-1 (162)

Amazon | https://www.alphaxiv.org/abs/2612.06623

从零预训练一个各种模态的自回归模型，60B MoE，在各种任务上分数都不错（分隔，文本，机器人动作...）

## FAR (163)

UCSD, adobe, haodong li, zhe lin | A Simple World Action Model, https://www.alphaxiv.org/abs/2612.07966

无未来监督，完全冻结 backbone，单步直出 action，主打一个快. 然而，真机 demo 就放了一个传送带 pick.

## 其他 index

- mem-ttt: robottt 但快速权重部分外挂

- AMP: 苹果的 agentic policies，VLM 写 python 并调用 harness SDK. 没什么特别的但是 robolab 分数很高.

- big bench: https://embodiverse.github.io/

