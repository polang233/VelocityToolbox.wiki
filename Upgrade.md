# 升级到 1.3.0

[Wiki 首页](https://github.com/polang233/VelocityToolbox/wiki) · [完整默认配置](https://github.com/polang233/VelocityToolbox/wiki/Configuration)

需要 Velocity 4.0+、Java 25+。先备份插件数据目录，替换 JAR 后完整重启代理。已有配置和语言文件不会自动覆盖。

## 从 1.2.x 升级

- 在 config.yml 中按最新默认配置补充 `resource-packs`。默认关闭，替换示例文件、子服名并删除不用的样例后再启用。
- 全服默认分配放在 `resource-packs.servers.default.packs`，各子服可以单独覆盖。`url: "@"` 表示不发包；`@文件.zip` 使用自托管，自动计算哈希；外部直链必须填实际 ZIP 的 SHA-1。详见 [资源包配置](https://github.com/polang233/VelocityToolbox/wiki/Resource-Packs)。
- `pack-host` 的基础设置仍可使用，按需补充 `security`。`public-url` 留空仍选局域网地址，公网服请填写玩家可访问的地址。
- 旧 `/vtb packs` 改为 `/vtb pack list`，旧 `/vtb vhosts` 改为 `/vtb server hosts`。使用脚本或细分权限时同步调整，`velocitytoolbox.admin` 仍可执行全部命令。详见 [命令与权限](https://github.com/polang233/VelocityToolbox/wiki/Modules)。
- 语言文件重新按模块分层。收到旧格式提示后，备份并移走旧 lang 文件，再执行 `/vtb reload` 生成新版，然后按新键名恢复自定义文字。新增繁体中文 `zh_tw`，详见 [语言文件](https://github.com/polang233/VelocityToolbox/wiki/Language)。

## 从资源包预发布分支升级

旧资源包格式不再兼容。备份 config.yml 后按新版样例调整：

- 全局 `delay`、`timeout`、`required`、`prompt` 移入 `settings`，`required-prompt` 改为 `prompt`。
- 每个包改为有序变体列表；`file` 改为 `url: "@文件.zip"`，`sha1` 改为 `hash`。
- `versions` 和 `permission` 放入 `conditions`。
- 默认分配放入 `servers.default.packs`。子服只配置 `packs`，`required` 和 `prompt` 放在变体或全局设置。
- 旧客户端用版本条件匹配完整单包，移除旧 `legacy` 字段。

重载校验失败会保留上次有效规则，按日志中的配置路径修正后再重载。

## 更新后检查

1. 执行 `/vtb info` 检查各模块状态。
2. 执行 `/vtb pack list` 检查生成的下载链接，并从玩家所在网络访问。
3. 用目标客户端进入对应子服，再执行 `/vtb pack status 玩家` 检查加载结果。

1.20.3+ 可叠加多个包；更早客户端只接收首个匹配的完整包。版本条件只选文件，不转换资源格式。更新时先在测试服核对材质、切服和必需包行为。
