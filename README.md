# deploy-templates

常用基础服务的 docker-compose 部署模板。

每个服务一个目录，通用使用方式：进入服务目录，`cp example.env .env` 并按需修改，然后 `docker compose up -d` 启动。各目录内的 README 有详细说明。

| 服务 | 说明 |
| --- | --- |
| [postgres](postgres/) | PostgreSQL 18 单机部署，含性能调优参数 |
| [qdrant](qdrant/) | Qdrant 1.18 向量数据库单机部署 |
| [redis](redis/) | Redis 8 单机部署，含内存上限与持久化配置 |
