# 快速开始

本文档将帮助你快速搭建和运行多平台音乐 API 服务。

## 环境要求

- Node.js >= 18.0.0
- npm 或 yarn
- (可选) Docker 和 Docker Compose

## 本地运行

### 1. 克隆项目

```bash
git clone https://github.com/tlyanyu/multiPlatformMusicApi.git
cd multiPlatformMusicApi
```

### 2. 安装依赖

```bash
npm install
```

### 3. 启动服务

```bash
npm start
```

服务默认启动在 `http://localhost:3000`

### 4. 测试接口

```bash
# 检查服务状态
curl "http://localhost:3000/status"

# 搜索歌曲
curl "http://localhost:3000/search?keywords=周杰伦&platform=netease"
```

## Docker 部署

### 快速运行（推荐）

使用预构建的 Docker 镜像：

```bash
docker run -d \
  --name music-api \
  -p 3000:3000 \
  -e CORS_ALLOW_ORIGIN=* \
  --restart unless-stopped \
  ghcr.io/tlyanyu/multiplatformmusicapi:latest
```

### 使用 Docker Compose

1. **默认启动**（使用预构建镜像）：

```bash
HOST_PORT=3000 docker compose up -d
```

2. **本地构建方式**：

编辑 `docker-compose.yml`，将预构建镜像注释掉，启用本地构建：

```yaml
music-api:
  # image: ghcr.io/tlyanyu/multiplatformmusicapi:latest  # 注释这行
  build:  # 取消这三行注释
    context: .
    dockerfile: Dockerfile
```

然后启动并构建：

```bash
docker compose up -d --build
```

## 配置选项

### 环境变量

创建 `.env` 文件（参考 `.env.example`）：

```env
# 服务配置
PORT=3000                # 服务端口
HOST=0.0.0.0            # 监听地址
NODE_ENV=production     # 运行环境

# 日志配置
LOG_LEVEL=info          # 日志级别: debug, info, warn, error

# CORS 配置
CORS_ALLOW_ORIGIN=*     # 允许的源，生产环境建议指定具体域名

# 酷狗平台配置
KUGOU_PLATFORM=default  # 酷狗平台类型: default 或 lite
```

### 启动选项

```bash
# 默认启动
npm start

# 调试模式（显示详细日志）
npm run debug

# 自定义端口
PORT=8080 npm start

# 自定义日志级别
LOG_LEVEL=debug npm start
```

## 验证安装

启动服务后，访问以下接口验证是否正常运行：

### 1. 检查服务状态

```bash
curl "http://localhost:3000/status"
```

响应示例：

```json
{
  "code": 200,
  "status": "success",
  "data": {
    "status": "online",
    "platforms": ["netease", "qqmusic", "kugou"],
    "concurrency": {
      "active": 0,
      "queued": 0,
      "available": 300
    },
    "timestamp": 1699084800000
  }
}
```

### 2. 测试搜索接口

```bash
# 网易云音乐
curl "http://localhost:3000/search?keywords=周杰伦&platform=netease"

# QQ音乐
curl "http://localhost:3000/search?keywords=周杰伦&platform=qqmusic"

# 酷狗音乐
curl "http://localhost:3000/search?keywords=周杰伦&platform=kugou"
```

### 3. 测试歌曲详情接口

```bash
# 网易云音乐
curl "http://localhost:3000/song/detail?ids=347230&platform=netease"
```

## 常见问题

### 端口被占用

如果默认端口 3000 被占用，可以修改端口：

```bash
PORT=8080 npm start
```

或在 `.env` 文件中修改：

```env
PORT=8080
```

### CORS 跨域问题

如果遇到跨域问题，可以设置允许的源：

```env
CORS_ALLOW_ORIGIN=http://yourdomain.com
```

或允许所有源（仅开发环境）：

```env
CORS_ALLOW_ORIGIN=*
```

### 接口返回 404

确保请求路径正确，并且包含 `platform` 参数。例如：

```bash
# 正确
curl "http://localhost:3000/search?keywords=test&platform=netease"

# 错误（缺少 platform 参数会使用默认的 netease）
curl "http://localhost:3000/search?keywords=test"
```

### Docker 容器无法访问

检查端口映射是否正确：

```bash
# 查看容器状态
docker ps

# 查看容器日志
docker logs music-api
```

## 下一步

- 查看 [API 概览](API-Overview) 了解所有可用接口
- 查看 [认证说明](Authentication) 了解如何使用需要登录的接口
- 查看各平台 API 文档：
  - [网易云音乐 API](Netease-API)
  - [QQ音乐 API](QQMusic-API)
  - [酷狗音乐 API](KuGou-API)

