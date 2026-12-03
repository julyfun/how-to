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

## robolab & molmospace & robotagentbench


- mem-ttt
