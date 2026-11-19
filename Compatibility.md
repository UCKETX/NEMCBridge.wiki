# 后端与版本兼容

网易侧以客户端 3.10 系列、房间内核 `1.21.130.0`、网易游戏协议 898 为目标。**房间版本和国际服版本是两回事**：桥接按连接识别后端协议，不用把网易房间改成后端版本。国际版直连玩家仍须匹配后端。Java 玩家不能用这个桥接直接加入网易房；可将 Geyser 的 Bedrock 入口用作后端。

## BDS 协议表

下表为已列档位和完成基础自动验证的官方 BDS 构建，不代表同协议所有补丁或游戏功能都已实机验收。网易 3.10.5.301327 曾与 BDS 1.21.130.4 通过真实客户端进服、聊天、挥手和挖掘验证；多数跨版本组合是合成网易客户端回归。

| 协议 | Bedrock 版本 | 已验证 BDS 构建 |
| --- | --- | --- |
| 859 | 1.21.120–1.21.123 | 1.21.123.2 |
| 860 | 1.21.124 | 1.21.124.2 |
| 898 | 1.21.130 | 1.21.130.4 |
| 924 | 26.0–26.2 | 1.26.0.2、1.26.2.1 |
| 944 | 26.10 | 1.26.10.4 |
| 975 | 26.20 | 1.26.20.5 |
| 1001 | 26.30 | 26.30.5 |
| 2168 | 26.40 | 26.40.8 |
| 2169 | 26.45 | 26.45.1 |
| 2193 | 26.50 系列 | 26.51.1 |
| 2225 | 26.60 | 26.60.6 |

表外协议不支持，不可通过修改 MOTD 或版本字符串解决。26.x BDS 必须打开哈希方块 ID。26.10/26.20 的测试构建对离线身份返回空 XUID；不要直接沿用旧 XUID 的 OP 或白名单规则，先在备份副本上复验。桥接兼容 ID 不是 Xbox 身份。

## 后端地址怎么填

| 后端传输 | 「国际服」地址格式 | 网络要求 |
| --- | --- | --- |
| RakNet | `主机:UDP端口`，如 `127.0.0.1:19132` | 桥接能访问 Bedrock 游戏 UDP 端口 |
| NetherNet | `http://主机:信令端口`；只有配置有效 TLS 才用 `https://` | 桥接要同时能访问 HTTP 信令与后端配置的 UDP 媒体端口 |

较新的 BDS 26.50/26.60 组合按 NetherNet 验证：设置 `transport=nethernet`，放通 `server-udp-ports` 配置的端口。此前验证的 26.30/26.40/26.45 BDS 使用 RakNet；不把更早的 NetherNet 信令格式视为已支持。

## Geyser 与其他服务端

- **Geyser：**所列 11 档协议均通过合成客户端基础进服、地形、聊天和连续动作测试。桥接只支持匹配的原版顺序方块表，须关闭 `gameplay.enable-custom-content`；支持该配置的构建须关闭 `advanced.bedrock.validate-bedrock-login`，并限制此入口只允许可信桥接机器访问。填写 Geyser 的 **Bedrock** 入口，不填 Java TCP 端口。BDS 的哈希方块配置无需加到 Java 服务端。NetherNet 模式下，还要确认 Geyser 的 WebRTC UDP 端口和信令声明地址都可从桥接主机访问。
- **其他固定构建：**Allay 0.14.0 / PocketMine-MP 5.44.3（1001）；PowerNukkitX 3.0.6、Nukkit snapshot 1252、Nukkit-MOT 1766、Cloudburst snapshot 162、Dragonfly 受测构建（2225）；Endstone 0.11.15 与 LeviLamina 26.60.4 分别在 BDS 26.60.6 组合验证，LeviLamina 使用 Windows。Nukkit 2168+ 的方块物品编码自动识别；实验性结果不延伸到任意插件或模组。
- 未知自定义方块表、行为包、客户端脚本及任意第三方模组没有通用兼容保证。新版原版物品也可能使用替代外观，详见 [资源包与皮肤](https://github.com/UCKETX/NEMCBridge/wiki/Resource-Packs)。

历史证据：[完整协议与构建记录](https://github.com/UCKETX/NEMCBridge/blob/dfa715fec08ab7a385d3269b20602bb18ea7e9ee/docs/multiversion.md) · [服务端实测组合](https://github.com/UCKETX/NEMCBridge/blob/dfa715fec08ab7a385d3269b20602bb18ea7e9ee/docs/server-compatibility.md) · [网易 3.10 适配记录](https://github.com/UCKETX/NEMCBridge/blob/dfa715fec08ab7a385d3269b20602bb18ea7e9ee/docs/netease-3.10.md) · [历史实机范围](https://github.com/UCKETX/NEMCBridge/blob/dfa715fec08ab7a385d3269b20602bb18ea7e9ee/docs/compatibility.md)
