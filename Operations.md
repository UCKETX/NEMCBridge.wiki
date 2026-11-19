# 日常运维

## 多账号和多房间

- 每个房间使用一个独立网易账号及对应的机器人令牌。同一账号同时登录或重复开房会互相挤掉线。多房间令牌应在 FGAuth 中明确指定各自账号，而非都「跟随当前使用的账号」。
- 每个机器人最多绑定一个国际服；同一后端可绑定多个机器人。启动或停止操作在「概览」按当前所选国际服生效，房名、密码和人数按房间保存。
- 房间容量为 2–30、默认 10，**包括房主机器人**；普通账号、不灭钻石、下界领主的上限分别为 10、20、30，以网易实际接受的账号权益为准。BDS 的 `max-players` 要容纳所有房间接入者及国际版直连玩家，不能用来提高网易房间限额。
- 「网易账号 → 好友」可处理好友申请，也可通过配套 FGAuth 发送网易启动器私信；不接收或同步回复，不必先开房。
- 掉线会重试，重开后房间号可能改变。若希望释放大厅名额，见 [自动转服（Beta）](https://github.com/UCKETX/NEMCBridge/wiki/Transfer-Gateway)。

## 数据目录与远程管理

```sh
./NEMCBridge -version
./NEMCBridge -headless -data-dir ./data -web-port 18321
./NEMCBridge -help
```

`-headless` 不自动打开浏览器；需显式安排开房时可加 `-run`，否则在概览手动开房。配置项参考 [公开配置示例](https://github.com/UCKETX/NEMCBridge/blob/main/config.example.json)。

| 文件或目录 | 用途 |
| --- | --- |
| `config.json` | 后端、房间、控制台等配置 |
| `secrets.dat` | 机器人令牌；Windows 使用当前用户 DPAPI，macOS/Linux 依赖文件权限 |
| `admin.json` | 管理员信息，密码以 bcrypt 哈希保存 |
| `auth-trust/` | 已信任的 FGAuth 公钥，升级或迁移时请保留 |
| `logs/keeper.log` / `logs/status.json` | 完整运行日志与状态快照 |

远程管理优先用可信私网或 SSH 转发，例如 `ssh -N -L 18321:127.0.0.1:18321 user@your-server`，再在本机打开 `http://127.0.0.1:18321/`。服务端防火墙仍应阻止 18321 被直接公网访问。忘记密码时先停止程序，再用原数据目录执行 `./NEMCBridge -data-dir ./data -reset-admin-password`，重新初始化；Windows 换成 `NEMCBridge.exe`。

## 升级与校验

- **控制台更新：**点顶栏版本号检查，选择「立即更新」。程序检查发布包 SHA256 与项目 Ed25519 签名后重启；更新前运行的房间会重新启动，房间号可能变更，控制台需要重新登录。
- **手动更新：**备份应用数据目录和 BDS 世界，停止旧程序，从 [Releases](https://github.com/UCKETX/NEMCBridge/releases/latest) 下载对应平台包，按 [发布校验文件](https://github.com/UCKETX/NEMCBridge/tree/main/release-metadata) 核对哈希，然后替换程序。不要覆盖自己的数据目录，也不要用示例配置替换生产配置。
- 迁移账号或操作系统时，在新环境重新填写令牌；遇到 FGAuth 公钥变化，先通过可信渠道确认验证站身份，不要盲删信任记录。

[完整配置字段与管理细节](https://github.com/UCKETX/NEMCBridge/blob/dfa715fec08ab7a385d3269b20602bb18ea7e9ee/docs/setup.md)
