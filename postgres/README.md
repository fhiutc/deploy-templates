# PostgreSQL

基于官方镜像 `postgres:18.4-trixie` 的单机部署模板。

## 快速开始

```bash
cp example.env .env
# 编辑 .env，至少修改 POSTGRES_PASSWORD
docker compose up -d
```

启动后连接方式：`psql -h 127.0.0.1 -p 5432 -U postgres`，或 `docker exec -it postgres psql -U postgres`。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `docker-compose.yml` | 部署定义，参数默认值与 PostgreSQL 官方默认一致 |
| `example.env` | 环境变量模板，其中调优值按 4 核 / 8G 共享云服务器调校 |
| `initdb.d/` | 放入 `.sql` / `.sh` 脚本，数据目录首次初始化时按文件名顺序执行 |
| `data/` | 数据目录（启动后自动生成，已被 .gitignore 忽略） |

## 配置说明

所有配置通过 `.env` 修改，分为两类生效时机：

- **重启生效**：修改后 `docker compose up -d` 即可；
- **仅初始化生效**：只在 `data/` 首次初始化时生效，之后修改需进库操作或删除数据目录重建。

### 基础配置

| 变量 | 默认值 | 生效时机 | 说明 |
| --- | --- | --- | --- |
| `POSTGRES_USER` | `postgres` | 仅初始化 | 超级用户名 |
| `POSTGRES_PASSWORD` | 无（必填） | 仅初始化 | 密码，未设置时容器拒绝启动 |
| `POSTGRES_DB` | `postgres` | 仅初始化 | 默认创建的数据库 |
| `POSTGRES_BIND_IP` | `127.0.0.1` | 重启 | 监听地址，需外部访问时改为 `0.0.0.0` |
| `POSTGRES_PORT` | `5432` | 重启 | 宿主机端口 |
| `POSTGRES_DATA_DIR` | `./data` | 重启 | 数据目录在宿主机上的路径 |
| `POSTGRES_INITDB_ARGS` | 空 | 仅初始化 | initdb 额外参数，如 ICU 中文排序规则 |
| `TZ` | `UTC` | 重启/初始化 | 容器时区；首次初始化时决定库的默认 timezone |

### 性能调优（均为重启生效）

| 变量 | example.env 取值 | 建议 |
| --- | --- | --- |
| `POSTGRES_MAX_CONNECTIONS` | `100` | 官方默认，一般够用 |
| `POSTGRES_SHARED_BUFFERS` | `1GB` | 分配给数据库的内存的 25%~50% |
| `POSTGRES_EFFECTIVE_CACHE_SIZE` | `3GB` | 可用内存的 50%~75%，不实际占用 |
| `POSTGRES_WORK_MEM` | `8MB` | 每连接每排序操作各占一份，勿设过大 |
| `POSTGRES_MAINTENANCE_WORK_MEM` | `256MB` | 加快 VACUUM、建索引 |
| `POSTGRES_RANDOM_PAGE_COST` | `1.1` | SSD/云盘用 1.1，机械盘保持 4.0 |
| `POSTGRES_SHM_SIZE` | `256mb` | /dev/shm 大小，并行查询依赖 |
| `POSTGRES_SHARED_PRELOAD_LIBRARIES` | 空 | 设为 `pg_stat_statements` 可启用慢查询统计 |
| `POSTGRES_LOG_MIN_DURATION_STATEMENT` | `-1` | 超过该毫秒数的 SQL 记入日志；-1 关闭 |

## 常用操作

```bash
# 查看日志（已配置轮转：10MB × 3 份）
docker logs -f postgres

# 修改调优参数后重启生效
docker compose up -d

# 逻辑备份 / 恢复
docker exec postgres pg_dump -U postgres -Fc <库名> > backup.dump
docker exec -i postgres pg_restore -U postgres -d <库名> < backup.dump

# 物理备份（需先停库，直接打包数据目录）
docker compose down && tar czf pg-data-backup.tar.gz data/ && docker compose up -d
```

## 注意事项

- **数据目录属主**：容器会把 `data/` chown 给容器内的 postgres 用户（uid 999），宿主机上浏览或删除需 sudo，属正常现象。
- **默认仅本机可访问**：端口只绑定 `127.0.0.1`，跨机器访问需在 `.env` 中改 `POSTGRES_BIND_IP=0.0.0.0`，并确认防火墙和密码强度。
- **小版本升级**：修改 `docker-compose.yml` 中的镜像 tag（如 `18.4` → `18.5`），然后 `docker compose pull && docker compose up -d`，数据兼容。
- **大版本升级**（如 18 → 19）：数据目录格式不兼容，不能直接换镜像，需 `pg_dump` 全量导出后在新版本中导入，或使用 `pg_upgrade`。
- **挂载点**：postgres:18 起官方镜像数据目录布局变更，卷挂载点为 `/var/lib/postgresql`，不是旧版的 `/var/lib/postgresql/data`；沿用旧挂载点会导致数据不持久化。
