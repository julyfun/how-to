---
title: "papers batch 22"
date: 2026-12-18 11:56:34
tags: ["papers"]
author: "julyfun.m5air"
os: "Darwin julyfundeMacBook-Air.local 27.0.0 Darwin Kernel Version 27.0.0: Tue Aug 11 21:02:59 PDT 2026; root:xnu-13432.1.9~1/RELEASE_ARM64_T8142 arm64"
assume-you-know: [computer]
confidence: 2
---

## PanoTac (173)

binglin wang, binghao huang, NYU | https://www.alphaxiv.org/pdf/2611.03520v1

传统触觉传感器有几种常见技术路线
- 压阻式
- 电容式
- 磁式：磁铁位移
- 视触觉：相机拍摄弹性材料

该硬件使用 384 个压阻测点描出接触轮廓，10 个磁力计补充形变方向，以 60 Hz 输出三通道触觉图.

实验测的是那种提瓶子感知其中有没有盐.

## SoTa (174)

Stanford, Jeannette Bohg, corl workshop | https://www.alphaxiv.org/abs/2610.02338

本文为人手和机器人手定制 2 种外形，保留 202 个 taxel（触觉单元）及相同的手部区域布局.

该手套虽然成本较低，但采集的数据没有关节角，仅用作 subtask 辅助监督，无法彻底解决跨本体问题.

- note: dexop 是连杆, dexcap 是外骨骼带手, dexumi 是打印手套

## Sparsh-X (175)

FAIR (meta), UW, Carolina Higuera. corl 2026 oral | https://www.alphaxiv.org/abs/2506.14754

作者试图同时捕捉接触形变、振动、运动和压力等互补信息，将 Digit360 的全部信号直接输入各自的编码器，

用约 100 万条无标注样本自监督训练学生网络，让它从部分输入预测教师网络给出的伪类别分布。

- 图像切成 patch 后线性投影
- 音频转成 log-mel 频谱再切块
- IMU 和压力信号分块并投影

随后经过 bottleneck self-attention 交换信息.

## LightManip-0 (176)

亮源新创 https://www.lightorigins.com/blog/lightmanip-0

ora-style AR sys2 + sys1, action tokenizer
