# RTX_Minecraft — 天空开拓者：科技纪元 RTX Remix 增量升级包 (v2)

将原版《天空开拓者：科技纪元 SkyExplorer-v0.2.4fix（2）》安全、一键升级为 **RTX Remix 光追 + 神经渲染 + A/N 卡自适应**版本（不修改原版存档与原版整合包目录，随时可切回原版）。

## 下载方式（已瘦身 62%–80%）

前往 **[Releases 最新版本](https://github.com/Seagull-4/RTX_Minecraft/releases/latest)** 按显卡二选一即可：

| 版本 | 适用显卡 | 压缩包体积 | 相比旧版 (`1.33 GB`) |
|---|---|---:|---:|
| **`SkyExplorerRTX-IncrementalUpgrade-v2-Universal.zip`**（全平台通用版） | **AMD RX 6000 / 7000 / 9000**、**NVIDIA RTX 20 / 30 / 40 / 50** | **~499 MB** | **↓ 62.6%** |
| **`SkyExplorerRTX-IncrementalUpgrade-v2-NVIDIA-Lite.zip`**（N 卡轻量版） | **NVIDIA RTX 40 / 50 系**（原生 DLSS 4 SR/RR + FG + NRC） | **~268 MB** | **↓ 79.9%** |

> 说明：单文件超过 GitHub 普通 Git 100 MB 限制，因此通过 GitHub Releases 分发；体积瘦身通过剔除未加载的 `nvngx_dlssnr/nvrtc64`（357 MB）、精简 6 套冗余 AMD 神经权重与运行时缓存（693 MB）、去重多份重复 DLL/字体（130 MB）以及对原版 TaCZ 1.2.0 原位打 1.2 MB 补丁（省 65 MB）实现，**100% 纯离线安装、零功能删减**。

## 使用方法（零门槛手操）

1. 下载并解压对应 ZIP 到任意目录（不要直接解压到原版整合包里面）；
2. 关闭 Minecraft 与 PCL2；
3. 双击运行解压目录内的 **`一键升级.cmd`**；
4. 按提示粘贴原版《天空开拓者：科技纪元SkyExplorer-v0.2.4fix（2）》文件夹路径（包含 `mods` 的目录）；
5. 回车确认新建的 RTX 版本目录（不改动原版）；
6. 完成后重新打开 PCL2，在版本列表选择新生成的版本直接启动即可（**开箱兼容原版 NeoForge 21.1.256 及 21.1.265，无需手动重装 NeoForge**）。

## v2 核心修复与优化（已在 AMD RX 9070 XT 4K + NVIDIA RTX 5060 2.5K 双机实测通过）

- **V7 渲染器与全模组兼容修复**：修复焰魔、女仆、多模组生物外壳全黑问题，修复 TaCZ 枪械与 Sable/Create 大型飞船渲染、修复 `skyexplorer-compat` 移除 Iris 依赖报错、自动移除与 DH 冲突的 `Chunky`；
- **原版一键启动缺陷全修复**：兼容 `NeoForge 21.1.256+`、修复原 `Apply-Upgrade.ps1` 破坏 `assetIndex.id` 与 `PCL/Setup.ini` 中文乱码问题、自动关闭原版 `fullscreen:true` 避免 `Ixeris` 切全屏死锁；
- **防卡顿与 16 GB / 24 GB+ 内存自适应**：内置平衡档 `rtxremix.chunk.*` 单帧区块/BLAS 限速、`c2me` 与 `DistantHorizons` 后台线程防抢占、`AllTheLeaks` 98% 防误扫、关闭原版光追云；
  - 16 GB 内存 + 8 GB N 卡（如 RTX 5060 笔记本 2.5K）：自动配置 `4.5G` 堆（`3.2G` 软上限）+ `DLSS Performance` + `Sparse 0.5` + `384 MB` 贴图预算 + `2× DLFG`；
  - 24 GB+ 内存 + 16 GB A 卡（如 RX 9070 XT 4K）：自动配置 `6G` 堆（`4.5G` 软上限）+ `OptiScaler FSR4 + OtterRR + FSRFG_Vk + Mochizuki dlssnr-amd (CC_SMALL_FP8_OPTIMIZED)` + `2048 MB` 贴图预算。

## 游戏内快捷键

- **`Insert`**：打开 OptiScaler 统一控制面板（含 NRControl 中文总控与帮助，A 卡 / N 卡 20-30 系）
- **`Ctrl + F1`**：打开 Mochizuki 神经渲染原生高级菜单（AMD 显卡）
- **`Alt + X`**：打开 NVIDIA RTX Remix 原生开发者菜单（NVIDIA 40/50 系）
- **`F8`**：一键开关 RTX 光追
