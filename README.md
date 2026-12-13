# 狩猎模型替换

国服卫月插件，可把普通战斗小怪或可攻击木人的本地外观换成选定的 S/A/B、SS 或 SS 随从，也可在角色面前生成本地演示模型。支持修改显示体型、播放动作与恢复外观。

## 安装

在卫月的「设置 → 第三方插件库」添加以下地址，刷新后搜索 **狩猎模型替换**。在游戏内输入 `/hms` 打开。

```text
https://raw.githubusercontent.com/Laficia/DalamudPlugins/main/pluginmaster.json
```

旧订阅和单插件订阅现仅显示迁移提示。已安装的插件可以继续使用。请先添加主库并刷新，再停用旧订阅。如安装来源仍为旧地址，请先备份并保留配置，再从主库重装。详见[换源步骤](https://github.com/Laficia/DalamudPlugins/blob/main/MIGRATION.md)。

当前为开发测试版。需要手动加载时，下载并解压 `latest.zip`，将解压后的 `HuntModelSwapCN.dll` 加入卫月的开发插件路径。

[使用指南](docs/USER_GUIDE.zh-CN.md) · [下载安装包](https://github.com/Laficia/HuntModelSwapCN/releases/latest)

## 开发

需要 .NET 10 SDK 和国服 Dalamud API 15。

```powershell
dotnet build src/HuntModelSwapCN -c Release
dotnet run --project tests/HuntModelSwapCN.Tests -c Release
```

默认引用 `%APPDATA%/XIVLauncherCN/addon/Hooks/dev`，可用 `-p:DALAMUD_HOME=路径` 指定其他 SDK 目录。

运行 `./scripts/Prepare-Release.ps1` 后，将暂存目录中的 `release-manifest.json` 与发行包一起交给发布工作流。确认安装包可下载后，用该清单更新 `Laficia/DalamudPlugins` 的 `plugins/HuntModelSwapCN/manifest.json`，再在主库运行 `scripts/Sync-Feeds.ps1` 生成正式订阅。本仓库根目录的 `pluginmaster.json` 仅用于迁移提示，请保留原文件。

[技术笔记](RESEARCH.md) · [第三方数据与许可](THIRD_PARTY_NOTICES.md) · [MIT 许可](LICENSE)
