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

不同传感器用不同 mlp 编码，然后输进 "Haptic Transformer"（使用其自己提出的 "Tactile-JEPA" 预训练）进行编码. 本身参数量 21.76M. demo 有转钥匙之类的还是不错的.

- 结果：接入本模块在 pi05 / lignbot-vla / dp / t-rex 上真机提点 14-25
    - 本身评估：指尖力恢复、接触中心定位、接触面积估计、未来力预测、触觉到视频帧检索
- 消融：自监督 tactile-jepa 特征比 VAE/MAE(masked ae) 特征重建更好
- future: 加入电容传感器，适配更多手

## robolab & molmospace & robotagentbench (158)

molmospaces 支持解耦后端.

robotagentbench (AetherAI thub.comUCSD):

## fast-rua (159)

星动纪元 (robotera)

qwen3.8-27B 写 python, sft 蒸馏 astra 轨迹并直接 GRPO. 速度很快 & 能写字

> 2,793 条轨迹做 SFT，把每轮推理压到一百来 token，再在 LIBERO 上做 GRPO 训三十步。整套下来 650 卡时、推理一轮不到一秒，PEAR 那边则是两万卡时以及十四五秒

例子: qwen3.8 write this:
```python
matches = robot.find("red block")
object_info = robot.measure(matches[0])
```

future work: 复杂规划和失败恢复可能需要更多思考; 力控、动态操作; 依赖 depth 会有噪声、遮挡、标定问题.

## cleo (160)

UCB, junyi zhang, haiwen feng | https://www.alphaxiv.org/abs/2612.07934

能颠乒乓球、打冰球和六臂叠杯子.

一种让 agent 仿真训练 policy 的框架，动机是“将推理转移到开发阶段”. 在仿真中，教师进行 OPD dagger. policy 架构用 pi05 和 qwen3.6-35B-A3B（输出 NAT 离散动作）. 支持用一个 qwen3.8-27B 做 sys2，不过论文没说哪些任务用了.

> 在 Blender 以及各种东西发力的情况下其实 Sim Data 的质量以及可以相当高以及完全可以直接用 Sim 训练在 Real 跑（这篇论文里面也展示了这一点，包括如果你的 Base Model 很好，甚至比如说不需要 Pretrain，就可以完成很不错的跨环境的泛化，这里自然就包括仿真的视觉风格）；至于 Physics，只能说只要不是重力加速度有问题，现在这个阶段什么摩擦力啥的暂时没那么重要，一般也不会出什么问题

future work: 绳子和纸张难以准确仿真，系鞋带和折纸盒等复杂任务需要参考视频或人工; 让智能体写出更擅长灵巧任务的仿真教师

## Neso (161)

MolinX Team | https://www.alphaxiv.org/pdf/2612.02557

模型是 qwen3.5-4B, 数据就是 Neso-27B 在 LIBERO-Spatial 仿真强化学习过程中生成的成功轨迹：筛选后约 1.8 万条. 输出形式为 json tool-call.

> 用 pear 的数据 sft, 用进度reward来训练VLM RL, Neso-27B 在 LIBERO-Spatial仿真环境里做3个阶段的 on-policy RL后训练（树状课程学习+可验证进度 reward +分阶段上下文退火）

future work: 受算力限制，训练只使用了 LIBERO-Spatial 这一套任务; 希望加入 sys1 降低延迟.

## FAR-1 (162)

Amazon | https://www.alphaxiv.org/abs/2612.06623

从零预训练一个各种模态的自回归模型，60B MoE，在各种任务上分数都不错（分隔，文本，机器人动作...）

## FAR (163)

UCSD, adobe, haodong li, zhe lin | A Simple World Action Model, https://www.alphaxiv.org/abs/2612.07966

无未来监督，完全冻结 backbone，单步直出 action，主打一个快. 然而，真机 demo 就放了一个传送带 pick.

> 取中间几层特征压成 256 个 token，后面接 H 个全零的动作占位 token 过 12 层 transformer，然后用 L1 loss 回归连续动作块

> 七编码器的横评，I-JEPA 最高、DINOv3 次之，三个视频模型只取 VAE encoder，在 LIBERO 上包揽倒数三名；而这个排序和 [2612.02077] LeanWAM: Lean Imagination for Efficient World Action Model Training 用离线探针测出来的一致，Wan VAE 的动作 R² 0.34、Cosmos 隐状态 0.30、DINOv3 0.48；一个是 100 条 episode 的逆动力学探针，一个是两万局的闭环成功率，而且是不同的团队的结论，似乎表明视频生成模型能出好看的画面不代表它的 latent 对动作有用。

> 说起来这也是 WAM 十宗罪之一，Image Cost 很贵，监督尽管是有效的但是会带来过拟合，但是相较于 Video WM，Image WAM 似乎有更有价值的 Latent

## 一些传统 CL 文章 (164)

- DemInf：用互信息（稳定的轨迹）给采集的轨迹排序。
- CUPID：估计每条示范对策略汇报的影响，删除有害的示范。需要 rollout 算 return，需要一大堆 gradient
- RoboDrop: warmup 过程中在线打分（根据梯度方向），筛除低质量的 trajectory
  - Trajectory Level 和 Transition Level 什么意思 不知道
  - 感觉也是很奇怪了，一个样本的梯度怎么看好坏。梯度更新方向算cosine
  - 我的意思是他怎么确定哪些事好的，哪些是坏的
  - 他的意思是用轨迹 对比“好的” 的梯度方向 来筛选。你得假设有一些是好的
  - <img src="https://how-to-1258460161.cos.ap-shanghai.myqcloud.com/how-to/20261214192338151.png"/>

- RECAP：不直接强化学习，用专家示范、自主数据和 dagger 数据训练一个 value function 判断什么行为更好，然后用 advantage conditioning 训练
- RL-100: 在 diffusion 过程中进行 clipped-PPO，呃这怎么 PPO. 我记得其实任务有点问题他这个 1000/1000

## Hindsight
- language-conditioned Hindsight: 只需要 1/5 GRPO 的 rollout。用 VLM 标注失败 rollout
- Hindsight self-distillation：基于 WAM。teacher 能看当前帧和未来帧，student 匹配 teacher 的去噪预测
- HINT-WAM 通过 hindsight encoder 和 gated cross attention 引入未来真实视频，提供监督。“在 student 自身访问的去噪状态上进行蒸馏”
  - ？“字节说在干净的上面蒸馏没有区别”

## 数据和 experience replay
- 文章：Why does policy updating cause forgetting?
- Does Pretraining change continual learning? 预训练 VLA 可能比我们想的更抗遗忘
- Experience Replay In the real world：交替学习单臂和双臂任务，固定 action normalization. ？提高 replay 频率可以解决问题
  - Experience replay（经验回放）就是把过去的训练经验存进缓冲区，之后抽取出来重复训练，让智能体既能学习新经验，也不容易忘记旧经验。
- Parameter isolation: CLARE，lora adapter 根据任务类型路由。依据 autoencoder 重建误差自动 routing 选择 Lora adapter
- LOTUS (2024): 从未分割的专家示范中发现可复用技能，更新或扩展技能库，利用 meta-controller 组合技能完成新任务
- Stellar：DPMM/HDP 建模任务与技能知识

## 其他 index

- mem-ttt: robottt 但快速权重部分外挂

- AMP: 苹果的 agentic policies，VLM 写 python 并调用 harness SDK. 没什么特别的但是 robolab 分数很高.

- big bench: https://embodiverse.github.io/
