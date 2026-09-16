# VelocityToolbox 使用文档

Velocity 4.0+ 运维工具箱，需要 Java 25+。

- [安装、功能与截图](https://github.com/polang233/VelocityToolbox#安装)
- [模块、命令与权限](https://github.com/polang233/VelocityToolbox/wiki/Modules)
- [资源包托管与下发](https://github.com/polang233/VelocityToolbox/wiki/Resource-Packs)：全服默认分配、子服覆盖、版本与权限、哈希和网络配置。
- [子服客户端版本限制](https://github.com/polang233/VelocityToolbox/wiki/Server-Versions)
- [语言文件](https://github.com/polang233/VelocityToolbox/wiki/Language)
- [完整默认配置](https://github.com/polang233/VelocityToolbox/wiki/Configuration)
- [English](https://github.com/polang233/VelocityToolbox/wiki/English)

资源包在 config.yml 的 resource-packs 中配置，HTTP 托管在 pack-host 中配置。两者默认关闭；启用前替换示例文件及子服名，删除不用的样例。

旧配置可以继续使用，需要下发时再补充 resource-packs，不加这段也不会启用下发。语言文件改动不多的话，建议备份后移走旧文件，再执行 /vtb reload 重新生成；自定义文案可按新键名补回。

[下载](https://github.com/polang233/VelocityToolbox/releases/latest) · [问题与建议](https://github.com/polang233/VelocityToolbox/issues)
