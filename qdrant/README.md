# Qdrant

基于官方镜像 `qdrant/qdrant:v1.18.3` 的向量数据库单机部署模板。

## 快速开始

```bash
cp example.env .env
# 编辑 .env，至少修改 QDRANT_API_KEY
docker compose up -d
```

启动后：

- REST API：`http://127.0.0.1:6333`，请求需携带 `api-key: <你的密钥>` 请求头
- Web UI：浏览器打开 `http://127.0.0.1:6333/dashboard`（需输入 API key）
- gRPC：`127.0.0.1:6334`

```bash
# 验证服务
curl http://127.0.0.1:6333/collections -H "api-key: <你的密钥>"
```

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `docker-compose.yml` | 部署定义，参数默认值与 Qdrant 官方默认一致（telemetry 除外见下） |
| `example.env` | 环境变量模板 |
| `data/` | 向量数据目录（启动后自动生成，已被 .gitignore 忽略） |
| `snapshots/` | 快照目录（同上） |

## 配置说明

所有参数修改 `.env` 后 `docker compose up -d` 重启即生效：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `QDRANT_API_KEY` | 无（必填） | API 访问密钥，未设置时容器拒绝启动 |
| `QDRANT_BIND_IP` | `127.0.0.1` | 监听地址，需外部访问时改为 `0.0.0.0` |
| `QDRANT_HTTP_PORT` | `6333` | REST API / Web UI 端口 |
| `QDRANT_GRPC_PORT` | `6334` | gRPC 端口 |
| `QDRANT_DATA_DIR` | `./data` | 数据目录宿主机路径 |
| `QDRANT_SNAPSHOTS_DIR` | `./snapshots` | 快照目录宿主机路径 |
| `QDRANT_ON_DISK_PAYLOAD` | `true` | payload 存磁盘而非常驻内存，内存紧张保持 true |
| `QDRANT_LOG_LEVEL` | `INFO` | TRACE / DEBUG / INFO / WARN / ERROR |
| `QDRANT_TELEMETRY_DISABLED` | `false` | example.env 中设为 true，关闭匿名统计上报 |
| `TZ` | `UTC` | 容器时区 |

需要更多 Qdrant 配置项时，任何官方配置都可以在 `docker-compose.yml` 的 `environment` 中以 `QDRANT__` 前缀环境变量的形式追加（层级用双下划线分隔），如只读密钥 `QDRANT__SERVICE__READ_ONLY_API_KEY`。

## 常用操作

```bash
# 查看日志（已配置轮转：10MB × 3 份）
docker logs -f qdrant

# 通过 API 创建 collection 快照（生成到 snapshots/ 目录）
curl -X POST "http://127.0.0.1:6333/collections/<集合名>/snapshots" -H "api-key: <你的密钥>"

# 物理备份（需先停库，直接打包数据目录）
docker compose down && tar czf qdrant-backup.tar.gz data/ && docker compose up -d
```

## 注意事项

- **默认仅本机可访问**：端口只绑定 `127.0.0.1`，跨机器访问需改 `QDRANT_BIND_IP=0.0.0.0`，并确认防火墙和 API key 强度。
- **升级**：修改镜像 tag 后 `docker compose pull && docker compose up -d`。官方要求版本逐个小版本号递进升级（如 1.17 → 1.18，不要跨版本跳跃），升级前建议先做快照或备份 `data/` 目录。
- **默认镜像以 root 运行**，`data/` 内文件属主为 root；如需非特权运行可改用 `v1.18.3-unprivileged` 镜像 tag（注意先处理好目录属主为 uid 1000）。
- **内存估算**：粗略按 `向量数 × 维度 × 4 字节 × 1.5` 估算常驻内存；内存不够时可在创建 collection 时启用 `on_disk: true`（HNSW 索引与向量都放磁盘）或量化压缩。
