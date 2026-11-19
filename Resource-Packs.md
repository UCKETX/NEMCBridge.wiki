# 资源包与皮肤

## 先判断是哪一类资源

| 来源 | 游戏里由谁接收 | 是否要服主安装 |
| --- | --- | --- |
| BDS 世界自己的材质包 | 国际版从 BDS 下载；网易端也会经桥接加载普通后端材质 | 要，按 BDS 世界配置 |
| 桥接的新版内容兼容包 | 网易桥接会话；不下发给国际版直连玩家 | 不用，桥接按后端协议自动下载、校验和缓存 |
| 国际版 4D 模型包 | 接受该包的国际版客户端 | 可选，且包和模型须已适配；安装包不附带模型文件 |

普通后端材质默认使用内置组件完成网易端预加载，**不会把经典材质加入实际加载栈**。通常无需在控制台勾选或在手机上导入文件。旧配置中的 `forward_resource_packs: false` 会迁移为启用。

## 安装后端自制材质

1. 将解压后的包放入 BDS 的 `resource_packs/`，确认包目录第一层有 `manifest.json`。
2. 在 `worlds/<level-name>/world_resource_packs.json` 的现有数组追加 `pack_id` 和 `version`，分别对应 manifest 的 `header.uuid` 和 `header.version`。更新时同步提升包版本及世界引用版本。
3. 重启 BDS，先用国际版直连核对实际材质。再重开桥接房间，让网易玩家重进检查；首次下载大包可能较慢。

已有自定义网易组件预加载配置的人可保留 `netease_resource_packs: true`。怀疑旧配置使经典材质仍参与加载时，可改回 `false` 使用默认内置流程。自制贴图和一套旧版实机资源已验证，不代表任意脚本、枪械、PBR 光影或加密商城资源可用。

## 4D 外观

从 [v1.5.1](https://github.com/UCKETX/NEMCBridge/releases/tag/v1.5.1) 起，普通桥接房间补齐网易原生 4D 装扮同步。国际版能显示的模型限已适配并与玩家名绑定的模型资源包；特定已验证的 4D 外观有普通皮肤回退，不保证任意商城模型都可跨端显示。

有兼容包时，按上面的步骤给 BDS 世界加载；可设 `texturepack-required=false` 允许国际版玩家选择是否接受下载。网易端自动跳过识别到的专用包 UUID，不影响其他后端包。

## 新版外观与已知缺口

新版后端的白杨、硫磺/朱砂、部分建筑变体及物品采用独立外观或旧版替代。白杨船在世界中仍使用白桦船体；稻草床行为、冰系实验内容、照片与唱片压制机不等同原生支持。需要逐项核对时看 [26.60 适配清单](https://github.com/UCKETX/NEMCBridge/blob/dfa715fec08ab7a385d3269b20602bb18ea7e9ee/docs/compatibility-status-26.60.md)。

[完整资源包验证与高级预加载记录](https://github.com/UCKETX/NEMCBridge/blob/dfa715fec08ab7a385d3269b20602bb18ea7e9ee/docs/resource-packs.md) 包含 Aplok Guns 1.1.8 的已知玩家透明问题、兼容副本与使用边界。
