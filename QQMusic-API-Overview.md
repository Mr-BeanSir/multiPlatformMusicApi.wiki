# QQ音乐 API 概览

QQ音乐平台支持 **69+ 个 API 接口**，涵盖音乐的核心功能。

## 📚 快速导航

### 核心功能模块

| 模块 | 接口数 | 说明 | 文档链接 |
|------|:------:|------|---------|
| 🔍 搜索 | 5 | 搜索歌曲、专辑、歌手、歌单、MV | [查看文档](QQMusic-API-Search) |
| 🎵 歌曲 | 7 | 歌曲详情、播放地址、歌词等 | [查看文档](QQMusic-API-Song) |
| 📀 专辑 | 4 | 专辑详情、新碟、收藏等 | [查看文档](QQMusic-API-Album) |
| 🎤 歌手 | 8 | 歌手详情、专辑、歌曲、MV等 | [查看文档](QQMusic-API-Artist) |
| 📝 歌单 | 9 | 歌单详情、创建、编辑等 | [查看文档](QQMusic-API-Playlist) |
| 🎬 MV | 12 | MV详情、播放、收藏等 | [查看文档](QQMusic-API-MV) |
| 👤 用户 | 8 | 用户信息、歌单等 | [查看文档](QQMusic-API-User) |
| 💬 评论 | 2 | 评论查看 | [查看文档](QQMusic-API-User) |
| 🔐 登录 | 3 | 二维码登录、刷新 | [查看文档](QQMusic-API-User) |
| 🎲 推荐 | 3 | 推荐歌曲、歌单、FM | [查看文档](QQMusic-API-User) |

## 🚀 快速开始

### 基本用法

所有QQ音乐接口都需要添加 `platform=qqmusic` 参数：

```bash
http://localhost:3000/{接口}?{参数}&platform=qqmusic
```

### 示例

```bash
# 搜索歌曲
curl "http://localhost:3000/search?keywords=周杰伦&platform=qqmusic"

# 获取歌曲详情
curl "http://localhost:3000/song/detail?ids=003OUlho2HcRHC&platform=qqmusic"

# 获取歌曲播放地址
curl "http://localhost:3000/song/url?id=003OUlho2HcRHC&platform=qqmusic"
```

## 📖 通用规则

### ID 格式说明

QQ音乐使用多种 ID 格式：

- `songid` - 数字格式的歌曲ID
- `songmid` - 字符串格式的歌曲mid（**推荐使用**）
- `albummid` - 专辑mid
- `singermid` - 歌手mid
- `dissid` - 歌单ID

### 认证说明

需要登录的接口需要提供：
- `uin` - 用户ID
- `qm_keyst` - 登录凭证

详见 [认证说明](Authentication#qq音乐认证)

### 注意事项

1. **搜索限制**：`limit` 参数建议不超过 30
2. **图片地址**：专辑/歌手图片需要拼接完整URL
3. **MV地址**：需要通过 `mv/url` 接口获取播放地址

## 🔗 相关文档

- [快速开始](Quick-Start)
- [认证说明](Authentication)
- [API 概览](API-Overview)
- [网易云音乐 API](Netease-API-Overview)
- [酷狗音乐 API](KuGou-API-Overview)

