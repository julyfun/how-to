---
title: "Survivalcraft 新发布"
date: 2026-12-02 14:02:30
tags: ["26", "12"]
author: "julyfun.m5air"
os: "Darwin julyfundeMacBook-Air.local 27.0.0 Darwin Kernel Version 27.0.0: Tue Aug 11 21:02:59 PDT 2026; root:xnu-13432.1.9~1/RELEASE_ARM64_T8142 arm64"
assume-you-know: [computer]
confidence: 2
---

作为 Survivalcraft 老玩家，我长久以来期待的场景就是它能支持远程联机，而大量的玩家自动演化出部落，互相投射弓箭和炸药.

我正在用海量的 token 和积极的 steering 复现完整的 Survivalcraft 2.4，花了大半个星期已经基本可玩了. 游戏框架用了我比较喜欢的 bevy ecs，人体工程学很好，并且将会默认支持以下新功能：
- 多人联机和自定义服务器
- 中英文支持
- UI 键位提示
- 全平台支持，包括 web

Let's see current result:

<img src="https://how-to-1258460161.cos.ap-shanghai.myqcloud.com/how-to/20261202194010607.png"/>

完成首版以后，将有如下更新方向：这些都是在服务器设置中可选，或者内置但玩法上可选的，2.4 版本的风味将可以保留：
- 支持联机语音
- 更好的画质
    - 光追
    - 内置高品质素材包
    - 生成式法线贴图
    - 壮观的落日和闪电
- 超高/超低地形和山脉构成的壮观景象
    - 预制一些地球上存在的地理风貌和建筑
- 添加工业产线
    - 安全区内大范围俯视，传送带和工业流水线
    - 支持全自动农业
    - 任何模式下都支持的编程器，导入模型自动构建
- 添加 NPC 和敌人部落
- 支持捣蛋猪风格的交通工具制作
- 添加更真实的物理
    - 可能会不再允许地形悬空
- 支持疾跑
- 风和暴风雪
- 添加在生成地形上预制的繁华区域作为开放服务器
    - 通过一些“协议”
    - 玩家可以用结构化数据自定义剧情和分享
- 允许更多战斗操作空间
- 提升便利性：
    - 更好容易上手的 UI
    - 类似 MC 的自动合成配方
    - 支持快速安装弓箭和其他远程武器，点击将操作栏中最前面的物资上膛
- 自动切换手柄和键盘
- 支持跨平台和浏览器客户端
- 支持自定义服装
- 全局地图
- 指派村民按照蓝图建造繁荣的城市

site: https://github.com/julyfun/survivalcraft-bevy
