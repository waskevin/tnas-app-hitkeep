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

