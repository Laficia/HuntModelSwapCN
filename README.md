# 狩猎模型替换

独立于 HHT 的《最终幻想 XIV》国服（API 15）卫月插件，用于本机预览狩猎怪外观与动作。

- **外观替换与生成**：将战斗小怪或可攻击木人替换为任意 S/A/B、SS 或随从外观，也可直接在面前生成本地预览。
- **细节控制**：支持调整体型倍率、旋转朝向、隐藏周围小怪，以及演示技能动作、击倒起身和 S 怪台词气泡。
- **仅本机生效**：不改动真实怪物身份、血量或战斗判定。

## 安装

在国服卫月「设置 → 第三方插件库」添加统一主订阅库：

```text
https://raw.githubusercontent.com/Laficia/DalamudPlugins/main/pluginmaster.json
```

刷新后搜索 **狩猎模型替换** 安装。输入 `/hms` 打开主窗口。

- [详细使用指南](docs/USER_GUIDE.zh-CN.md)
- [安装包下载](https://github.com/Laficia/HuntModelSwapCN/releases)

## 本地编译

```powershell
dotnet build src/HuntModelSwapCN -c Release
dotnet run --project tests/HuntModelSwapCN.Tests -c Release
```

第三方数据与许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 和 [LICENSE](LICENSE)。
