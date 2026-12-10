# 狩猎模型替换

国服卫月插件，可把普通战斗小怪或可攻击木人的本地外观换成选定的 S/A/B、SS 或 SS 随从，也可在角色面前生成本地演示模型。支持修改显示体型、播放动作与恢复外观。

## 安装

在卫月的「设置 → 第三方插件库」添加以下地址，刷新后搜索 **狩猎模型替换**。在游戏内输入 `/hms` 打开。

```text
https://raw.githubusercontent.com/Laficia/DalamudPlugins/main/pluginmaster.json
```

此前使用的单独订阅 `https://raw.githubusercontent.com/Laficia/HuntModelSwapCN/main/pluginmaster.json` 继续保持兼容同步。

当前为开发测试版。需要手动加载时，下载并解压 `latest.zip`，将解压后的 `HuntModelSwapCN.dll` 加入卫月的开发插件路径。

[使用指南](docs/USER_GUIDE.zh-CN.md) · [下载安装包](https://github.com/Laficia/HuntModelSwapCN/releases/latest)

## 开发

需要 .NET 10 SDK 和国服 Dalamud API 15。

```powershell
dotnet build src/HuntModelSwapCN -c Release
dotnet run --project tests/HuntModelSwapCN.Tests -c Release
```

默认引用 `%APPDATA%/XIVLauncherCN/addon/Hooks/dev`，可用 `-p:DALAMUD_HOME=路径` 指定其他 SDK 目录。

[技术笔记](RESEARCH.md) · [第三方数据与许可](THIRD_PARTY_NOTICES.md) · [MIT 许可](LICENSE)
