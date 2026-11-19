# 快速开始

建议先用同一台机器上的 BDS 建立一个普通房间。确认网易和国际版都能进入同一个世界，再考虑外网部署、多房间或转服网关。

## 1. 准备 BDS 和房主账号

使用已验证的官方 BDS 1.21.130.4 起步。若已在使用 26.x 或 Geyser，请先看 [后端与版本兼容](https://github.com/UCKETX/NEMCBridge/wiki/Compatibility)。另外，准备一个自己的网易机器人账号和对应的 FGAuth 机器人令牌；项目不分发令牌。

在 BDS 的 `server.properties` 中设置并重启 BDS：

```properties
online-mode=false
compression-algorithm=zlib
block-network-ids-are-hashes=true
```

**安全提醒：**关闭 Xbox 登录验证后，名称、UUID、XUID 不能证明玩家的正版身份。先把后端端口限制在可信网络和桥接主机内；确需开放国际版直连时，按自己的部署范围控制访问与权限。不要仅靠名称判断谁应当有管理权限。

## 2. 下载并启动

从 [最新正式版](https://github.com/UCKETX/NEMCBridge/releases/latest) 下载：常见 Windows PC 和 x86 Linux 选 `amd64`；Apple Silicon 或 ARM 主机选 `arm64`；Intel Mac 选 `amd64`。Windows 解压后运行 `NEMCBridge.exe`，Linux/macOS 在解压目录执行：

```sh
chmod +x NEMCBridge
./NEMCBridge -data-dir ./data
```

本机打开 [http://127.0.0.1:18321/](http://127.0.0.1:18321/)，输入终端显示的一次性初始化码，再设置管理员账号和密码。控制台默认监听所有 IPv4 网卡且使用 HTTP，不要直接暴露到公网。

## 3. 绑定并开房

1. 「设置」填入可信的 FGAuth 地址（默认 `https://fgauth.ucket.top`）；令牌会发送给你选择的验证站。
2. 「国际服」添加 Bedrock 后端。例如同机 RakNet BDS 填 `127.0.0.1:19132`；NetherNet 使用 [不同的地址格式](https://github.com/UCKETX/NEMCBridge/wiki/Compatibility#后端地址怎么填)。
3. 「网易账号」添加机器人令牌，再在「桥接」把账号绑定到目标国际服。
4. 「概览」选择对应国际服，点击「启动房间」并复制房间号。启动程序本身默认不会自动开房。

## 4. 验证进服

让网易玩家在「本地联机」搜索房间号；国际版 Bedrock 玩家直接使用后端服务器的 Bedrock 入口。两端进入同一个世界后，验证互相可见、中文聊天和一次方块放置。国际版直连玩家不占网易房间名额，但仍占后端容量。

如果停在房间列表、加载中或提示版本错误，按 [常见问题](https://github.com/UCKETX/NEMCBridge/wiki/Troubleshooting) 对照排查。
