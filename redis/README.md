# Redis

基于官方镜像 `redis:8.8.0-trixie` 的单机部署模板。

## 快速开始

```bash
cp example.env .env
# 编辑 .env，至少修改 REDIS_PASSWORD
docker compose up -d
```

启动后连接方式：`redis-cli -h 127.0.0.1 -p 6379 -a <密码>`，或 `docker exec -it redis redis-cli -a <密码>`。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `docker-compose.yml` | 部署定义，参数默认值与 Redis 官方默认一致 |
| `example.env` | 环境变量模板，含共享服务器的内存上限建议值 |
| `data/` | 数据目录，存放 RDB 快照与 AOF 日志（启动后自动生成，已被 .gitignore 忽略） |

## 配置说明

所有参数修改 `.env` 后 `docker compose up -d` 重启即生效：

| 变量 | example.env 取值 | 说明 |
| --- | --- | --- |
| `REDIS_PASSWORD` | 无（必填） | 访问密码，未设置时容器拒绝启动；避免包含 `$` 和引号 |
| `REDIS_BIND_IP` | `127.0.0.1` | 监听地址，需外部访问时改为 `0.0.0.0` |
| `REDIS_PORT` | `6379` | 宿主机端口 |
| `REDIS_DATA_DIR` | `./data` | 数据目录宿主机路径 |
| `REDIS_MAXMEMORY` | `512mb` | 内存上限，`0` 为不限制；共享服务器建议设上限防 OOM |
| `REDIS_MAXMEMORY_POLICY` | `noeviction` | 存储用 `noeviction`（写满报错）；缓存用 `allkeys-lru`（自动淘汰） |
| `REDIS_APPENDONLY` | `yes` | AOF 每秒落盘，重启最多丢 1 秒数据；纯缓存可设 `no` |
| `REDIS_SAVE` | `3600 1 300 100 60 10000` | RDB 快照触发条件（秒数 变更次数 成对出现），空字符串关闭 |
| `TZ` | `Asia/Shanghai` | 容器时区 |

需要更多配置项时，在 `docker-compose.yml` 的 `command` 中继续追加 `--参数名 值` 即可，任何 redis.conf 指令都支持。

## 常用操作

```bash
# 查看日志（已配置轮转：10MB × 3 份）
docker logs -f redis

# 热备份：触发 RDB 快照后拷贝 dump.rdb（无需停机）
docker exec redis redis-cli --no-auth-warning -a <密码> bgsave && cp data/dump.rdb /备份路径/

# 冷备份（停机打包整个数据目录，含 AOF）
docker compose down && tar czf redis-backup.tar.gz data/ && docker compose up -d

# 查看内存使用情况
docker exec redis redis-cli --no-auth-warning -a <密码> info memory | grep used_memory_human
```

## 注意事项

- **默认仅本机可访问**：端口只绑定 `127.0.0.1`。Redis 密码可被高速暴力穷举，如需暴露到公网务必用强随机长密码并配置防火墙。
- **密码可见性**：`requirepass` 通过命令行传入，宿主机上 `docker inspect` 可见，请保管好服务器登录权限和 `.env` 文件。
- **内存策略**：当缓存用时把 `REDIS_MAXMEMORY_POLICY` 改为 `allkeys-lru`，否则内存到达上限后写入会直接报错。
- **数据目录属主**：容器会把 `data/` chown 给容器内的 redis 用户（uid 999），宿主机上操作需 sudo。
- **升级**：RDB/AOF 格式向上兼容，修改镜像 tag 后 `docker compose pull && docker compose up -d` 即可；不支持降级回旧版本。
- **容器名冲突**：如宿主机已有名为 `redis` 的容器，修改 `docker-compose.yml` 中的 `container_name`。
