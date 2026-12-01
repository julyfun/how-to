---
title: "survivalcraft-bevy 开发日志"
date: 2026-11-30 20:03:18
tags: ["26", "11"]
author: "julyfun.m5air"
os: "Darwin julyfundeMacBook-Air.local 27.0.0 Darwin Kernel Version 27.0.0: Tue Aug 11 21:02:59 PDT 2026; root:xnu-13432.1.9~1/RELEASE_ARM64_T8142 arm64"
assume-you-know: [computer]
confidence: 2
---

## 12/1
- 尽管fps稳定60+，左右晃动镜头也很丝滑，但是行走在地面时看起来地面移动帧率很低，可能是镜头位置更新频率问题？仅猜测，请解决
- 格子中的3d物体特别模糊，包括背包和箱子
- 暂停和打开箱子时，雨不可见了

## 11/30
- [x] 英文字体下，很多地方未使用游戏默认的特殊英文字体。
- [x] 需要添加自我查看（带身体渲染的那个）界面的按钮
- [x] 便捷合成界面，正确摆放配方时，预览处会有一瞬间的图闪烁，可能是有一瞬间的错图
- [x] 工作台3d贴图错误

## 未来
- 疾跑
- 快速安装弓箭，点击将操作栏中最前面的箭上膛
    - 手柄和键盘
