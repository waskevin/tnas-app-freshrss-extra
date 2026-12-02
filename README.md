# FreshRSS for TerraMaster TOS

独立应用说明与部署配置。

- 上游：https://github.com/FreshRSS/FreshRSS
- Docker镜像：`freshrss/freshrss:1.31.0`
- 目标架构：`linux/amd64`、`linux/arm64`

```bash
docker compose up -d
```

容器端口 `80` 映射到示例宿主端口 `35530`，数据持久化到 `./app-data:/var/www/FreshRSS/data`。
