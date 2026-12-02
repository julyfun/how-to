---
title: "papers batch 19"
date: 2026-11-25 16:59:44
tags: ["papers"]
author: "julyfun.m5air"
os: "Darwin julyfundeMacBook-Air.local 27.0.0 Darwin Kernel Version 27.0.0: Tue Aug 11 21:02:59 PDT 2026; root:xnu-13432.1.9~1/RELEASE_ARM64_T8142 arm64"
assume-you-know: [computer]
confidence: 2
---

## wall-oss-1.0 (150)

自变量 Ryan Yu, qian wang | https://x2robot.com/en/blog/wall-oss-1

主要是从 qwen3.5-base 开始就做 co-training，没有分阶段预训练. 另外一个 x-tokenizer 统一不同类型本体编码为离散动作.

demo 有一个用剪刀剪纸，其他没什么特别的.

## OmniAct (151)

UW 华盛顿大学，xiang fan | https://www.alphaxiv.org/abs/2611.33158v1

单策略适应百万种本体. 具体来说输入端构建运动学图用 Fourier 特征编码等方式编码完整本体信息，输出端则是老方法：对多余自由度 noise sampling mask & loss mask.

基模是 siglip2 + qwen2.5vl

## B-spline Policy (152)

哈佛 Xiaoshen Han, Yilun Du | https://www.alphaxiv.org/abs/2607.09648

从预测 action chunk 改为预测 B-spline 关键点. 本文声称能让轨迹更平滑，且可以调快慢. 实验接到 DP 和 ACT 上做的.

## SWAM (153)

👍🏻 yu zhou, xinyuan xia, yanwei li | https://www.alphaxiv.org/abs/2611.12870

注意力就是 action_to_video_only (IDM).

- 详细且含环境信息的标注最好
- 机器人数据标注：详细描述加环境信息
- UMI 动作标签覆盖率越高越好
- Ego 与 UMI 1:1 采样最好
- WM 部分原生输入比 DINO / SIGLIP / QWEN-VL 好

## Any2Act (154)

银河通用, 弋力, https://www.alphaxiv.org/abs/2611.32353

ICL 特化 policy，做了数据 camera 对齐，同任务成对数据训练，训练模型具有判断所处示范进度的能力(从而 failure recovery); 接入新机器训练一个 1.9% 的 LoRA.

## real2worlds2real (155)

UCB, NV, ruihai wu | https://www.alphaxiv.org/pdf/2611.31098v2

agentic real2sim，然后 sim 扰动（可以扰动操作物体）和 dagger（用其他策略，并非人类干预），agentic 优化全流程.

## 4d-hof (156)

shiqi li, cheng zhang, TAM（得克萨斯州农工）, NVIDIA | https://www.alphaxiv.org/abs/2610.08782

一套 hand-object interaction (HOI) real2sim 流水线.
- VLM 给出文字 -> wilor 估计手 mano 几何参数 -> 物体用 moge-3 + foundation pose 估计位姿.

- 结果：在 HO3D-v3 和 DexYCB bench 上比过去方法更快.
- 消融：移除跨帧时序自注意力，重建严重变差
- 局限：依赖可靠初始化；限制于单手、刚性物体
