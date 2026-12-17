# 本体职业队伍名称兼容补丁

补丁保留仅含本体职业的官方队伍名称。实际 MOD 目录是 `Party-Names-Compatibility/`，其中包含 `project.xml`、`modfiles.txt` 和队伍名称表。仓库顶层的 Git 配置和说明文件无需安装。

## 安装

将本仓与 `dd-mod-workspace` 放在同一父目录下。退出游戏，在本仓根目录先核对计划，再创建软链接。

```bash
../dd-mod-workspace/install-mods.sh --source ./Party-Names-Compatibility --dry-run
../dd-mod-workspace/install-mods.sh --source ./Party-Names-Compatibility
```

也可手动将 `Party-Names-Compatibility/` 整个子目录复制到游戏的 `mods/` 下。随后在模组管理器中扫描并启用 `Party_Names_Compatibility`。

参见 [MOD 说明中的完整数据与实机验证记录](Party-Names-Compatibility/README.md)。
