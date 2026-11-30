# HitKeep for TerraMaster TOS

HitKeep 是自托管的隐私友好网站分析服务，提供 Angular 仪表盘、DuckDB 数据、归档和备份。官方容器监听 8080，NAS 映射端口为 10002；数据、归档和备份分别持久化到 `/var/lib/hitkeep/data`、`/var/lib/hitkeep/archive`、`/var/lib/hitkeep/backups`。


## 应用信息

- 上游项目：https://hitkeep.com/
- Docker 镜像：`pascalebeier/hitkeep:2.18`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name hitkeep --restart unless-stopped -e TZ=Asia/Shanghai pascalebeier/hitkeep:2.18
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

## 应用简介

本文档说明本应用在 TerraMaster TOS 上的部署与使用方式；具体功能以应用本身及上游项目文档为准。

## 双架构支持

应用元数据与安装材料按 linux/amd64 和 linux/arm64（aarch64）双架构维护；部署时请使用与设备架构匹配的包。

## 配置与数据

请先查看 `docker-compose.yml` 中的环境变量、端口和卷挂载。将持久化目录放在 NAS 数据卷中，并为必填密钥设置强随机值。

## 合规与维护

镜像版本按固定标签维护；许可证、上游来源和第三方声明见 `NOTICE.md`、`LICENSE`（如有）及相关链接。问题反馈请使用 GitHub Issues。

## 相关链接

上游项目、许可证和维护入口以 `app-metadata.json`、`NOTICE.md` 及仓库中的链接为准。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
