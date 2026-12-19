# RTX_Minecraft

SkyExplorer（《天空开拓者：耕云纪元》）的 RTX Remix + AMD/神经渲染兼容增量升级包发布仓库。

## 下载

- [最新版本 Release](https://github.com/Seagull-4/RTX_Minecraft/releases/latest)
- 发布附件：`SkyExplorerRTX-IncrementalUpgrade.zip`

> 附件约 1.30 GiB，超过 GitHub 普通 Git 的单文件 100 MB 限制，因此以 Release 附件形式发布。

## 使用方法

1. 下载并解压 ZIP。
2. 关闭 Minecraft 与 PCL2。
3. 进入解压后的 `SkyExplorerRTX-IncrementalUpgrade` 目录，双击 `一键增量升级.cmd`。
4. 按提示输入原版《天空开拓者：耕云纪元》的版本目录路径（需包含 `mods` 文件夹）。
5. 输入新的 RTX 版本目标目录。建议使用新的空目录，避免覆盖现有 RTX 实例。
6. 升级完成后重新打开 PCL2，选择新版本启动。

脚本会自动移除冲突的 OpenGL/Sodium/Iris/Voxy 等模组，加入 RTX Remix、Distant Horizons、CreateBetterFPS RTX 兼容版等，并部署 OptiScaler、OtterRR、神经渲染组件和中文控制面板，随后按本机显卡自动适配。

## 快捷键

- `Insert`：OptiScaler 统一面板
- `Ctrl+F1`：Mochizuki 神经渲染高级诊断菜单（AMD 显卡）
- `Alt+X`：NVIDIA RTX Remix 开发者菜单（NVIDIA 显卡）
- `F8`：切换 RTX 光追

详细说明见包内 `README-升级说明.txt`。原版整合包不会被修改。
