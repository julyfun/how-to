---
title: "scbevy 内存优化"
date: 2026-12-11 23:43:43
tags: ["26", "12"]
author: "4070s wsl julyfun"
os: "Linux DESKTOP-VDB57PP 5.15.167.4-microsoft-standard-WSL2 #1 SMP Tue Nov 5 00:21:55 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux"
assume-you-know: [computer]
confidence: 2
---

# 桌面端内存优化 TODO（兼容 README 未来规划）

基线（Windows, RTX 4070 SUPER, 448 m 视距, `zh-CN`, `release`）：
- 优化前：`release` `.exe` 138.7 MB；主菜单 625 MB WS / 712 MB Priv；`--play` (Vulkan) **1,609 MB WS / 1,982 MB Priv**，(DX12) **1,597 MB WS / 1,596 MB Priv**。
- 第一批（`082f9fb9`）：`--play` (Vulkan) **953 MB WS / 1,691 MB Priv**。
- 第二批（`dedaafff`）：`release` `.exe` **130.5 MB**（`dev` `.exe` 60.0 → **48.9 MB**）；主菜单 **697 MB WS / 622 MB Priv**；`--play` (Vulkan) **945 MB WS (-41%) / 1,129 MB Priv (-43%, -853 MB)**。
- 第三批（`d602f322` + `sc-validation` feature）：`dev` 无 `validation` `.exe` 进一步降到 **39.9 MB（-33.5%）**；`dev --play`（含 132 MB `bevy_dylib.dll`、关 VK 层）已降至 **984 MB WS / 1,142 MB Priv**；静态桌面 `release` 额外生效 `mimalloc` 与 24B 紧凑地形顶点 + `draw-models24` 按需 LRU。

## 第一阶段：基础存储、共享与构建瘦身

- [x] 区块改为动态垂直 16×16×16 Section + Palette 压缩（`min_section_y + Vec<Arc<BlockSection>>`，兼容未来超高/超低地形）
- [x] 光照改为 16×16×16 4-bit nibble Section + 全局共享 `Uniform(0..=15)`，并移除客户端 `Terrain.lights` 原始 RLE 网络包缓存（改为 24B `LightMeta`）
- [x] 单机本地模式不可变 `Arc<Section>` 写时复制（COW）共享（`ServerMessage::LocalChunk` / `LocalLight` + `mesh_snapshot` 零拷贝）
- [x] 全平台启用径向区块剔除（桌面端与服务端同步圆形窗口，保留 3×3 halo 安全余量）
- [x] 去掉 `include_json!` 对 `tests/fixtures/` 的二进制内嵌（改为工作区磁盘按需读取）
- [x] 移除 68 个文件共 75 处直接 `include_bytes!`/`include_str!(".../tests/fixtures/...")` 二进制内嵌（统一改为 `sc_core::test_fixtures::include_fixture_*` 磁盘按需读取）
- [x] 将 `sc-validation` 模块本身移出默认 `client` 构建（独立 `validation` feature，`dev` 默认开启，生产 `run_client()` 抽离至 [src/lib.rs](file:///c:/Users/julyfun/Documents/GitHub/julyfun/survivalcraft-bevy/src/lib.rs)，QA runner 归位 [src/validation_runner.rs](file:///c:/Users/julyfun/Documents/GitHub/julyfun/survivalcraft-bevy/src/validation_runner.rs)）
- [ ] ~~`[profile.release]` 启用 `lto = "thin"` 与 `strip = "symbols"`~~（Windows MSVC 实测 `.exe` 反增 138.7 → 144.7 MB、编译慢 9 分钟，已回滚）

## 第二阶段：网格、常驻资产与远景架构

- [x] 地形与火焰网格索引压缩为 `Indices::U16`（顶点数 ≤ 65535 时省 50% 索引缓冲，超限时自动回退 `U32`）
- [x] 地形紧凑顶点格式（56 B → 24 B：`POSITION(12B) + UV_0(8B) + Unorm8x4 PACKED_COLOR(4B)`，通过 `FogExtension::specialize` 直连 Bevy 原生顶点着色器，保留完整法线模式供未来生成式法线贴图与光追使用）
- [x] 桌面端默认开启 `SCB_UNLIT_TERRAIN` 轻量原版地形管线（保留 `FogExtension::unlit_terrain` 运行时开关，兼容未来 PBR/法线贴图/光追高画质档位）
- [ ] 完整画质分档按需加载（高画质素材包/法线贴图/光追 BLAS·TLAS 仅在高画质档分配）
- [ ] 拆分「活跃模拟半径（64–128 m）」与「远景 LOD 渲染半径（最高 448 m+）」（为超高山脉、工业产线大范围俯视与全局地图铺路）
- [x] `draw-models24`（原解压常驻 40–45 MB）改为流式索引 + 128 条有界 LRU 按需解码缓存（纹理查询零解码）
- [x] 统一桌面端直接启动时的字体资产路径（无 `SC_ASSETS` 时自动复用 `target/desktop-assets/` 中 3.02 MB 裁剪版 `Xiaolai-Regular.ttf`，不再直接加载 21.2 MB 全量字体）
- [x] 保守收紧桌面端 `TaskPoolPlugin` 线程池上限（Compute 4、AsyncCompute 2、IO 2，保留未来工业产线/物理/NPC 多核能力）
- [x] 原生桌面端静态 release 构建接入 `mimalloc` 全局分配器（不动 Android / iOS / Wasm 及动态链接 `dev`）

