# 多平台音乐 API 文档

欢迎使用多平台音乐 API！这是一个统一的多平台音乐 API 服务，支持网易云音乐、QQ音乐、酷狗音乐等平台。

## 📚 文档导航

### 快速开始
- [快速开始](Quick-Start) - 安装、配置和运行指南
- [认证说明](Authentication) - 各平台登录和认证方法

### API 文档
- [API 概览](API-Overview) - 所有支持的接口总览

#### 网易云音乐 API（362+ 接口）
- [网易云音乐 API 概览](Netease-API-Overview) - 平台总览和接口导航
- [搜索](Netease-API-Search) | [歌曲](Netease-API-Song) | [专辑](Netease-API-Album) | [歌手](Netease-API-Artist)
- [歌单](Netease-API-Playlist) | [评论](Netease-API-Comment) | [用户](Netease-API-User)
- [其他功能](Netease-API-Other) - 云盘、云贝、音乐人、VIP等

#### QQ音乐 API（69+ 接口）
- [QQ音乐 API 概览](QQMusic-API-Overview) - 平台总览和接口导航
- [搜索](QQMusic-API-Search) | [歌曲](QQMusic-API-Song) | [专辑](QQMusic-API-Album) | [歌手](QQMusic-API-Artist)
- [歌单](QQMusic-API-Playlist) | [MV](QQMusic-API-MV) | [用户](QQMusic-API-User)

#### 酷狗音乐 API（151+ 接口）
- [酷狗音乐 API 概览](KuGou-API-Overview) - 平台总览和接口导航
- [搜索](KuGou-API-Search) | [歌曲](KuGou-API-Song) | [专辑](KuGou-API-Album) | [歌手](KuGou-API-Artist)
- [歌单](KuGou-API-Playlist) | [评论](KuGou-API-Comment) | [用户](KuGou-API-User) | [登录](KuGou-API-Login)
- [场景音乐](KuGou-API-Scene) | [其他功能](KuGou-API-Other) - 主题音乐、曲谱、听书等

#### Bilibili API（4+ 接口）
- [Bilibili API 概览](Bilibili-API-Overview) - 平台总览和接口导航
- [搜索建议](Bilibili-API-Search#搜索建议) | [搜索](Bilibili-API-Search#综合搜索) | [视频](Bilibili-API-Video) | [用户](Bilibili-API-User)

## ✨ 主要特性

- 🎯 **统一接口** - 一套API规范，多个平台支持
- 🚀 **高性能** - 智能缓存、并发控制、异步日志
- 🔒 **安全可靠** - 完整的参数验证和错误处理
- 📦 **开箱即用** - Docker 部署支持
- 🎨 **易于扩展** - 模块化设计，方便添加新平台

## 🎼 支持平台

| 平台 | API数量 | 支持功能 |
|------|:-------:|----------|
| 网易云音乐 | 362+ | 搜索、歌曲、专辑、歌手、榜单、歌词、评论、MV、用户、电台等 |
| QQ音乐 | 69+ | 搜索、歌曲、专辑、歌手、榜单、歌词、评论、MV、用户等 |
| 酷狗音乐 | 151+ | 搜索、歌曲、专辑、歌手、榜单、歌词、评论、视频、用户、FM等 |
| Bilibili | 4+ | 搜索建议、搜索、视频信息、用户信息等 |

## 🚀 快速示例

### 搜索歌曲

```bash
# 网易云音乐搜索
curl "http://localhost:3000/search?keywords=周杰伦&platform=netease"

# QQ音乐搜索
curl "http://localhost:3000/search?keywords=周杰伦&platform=qqmusic"

# 酷狗音乐搜索
curl "http://localhost:3000/search?keywords=周杰伦&platform=kugou"

# Bilibili搜索
curl "http://localhost:3000/search?keyword=音乐&platform=bilibili"
```

### 获取歌曲详情

```bash
# 网易云音乐
curl "http://localhost:3000/song/detail?ids=347230&platform=netease"

# QQ音乐
curl "http://localhost:3000/song/detail?ids=003OUlho2HcRHC&platform=qqmusic"

# 酷狗音乐
curl "http://localhost:3000/audio?hash=XXXXX&platform=kugou"

# Bilibili播放地址
curl "http://localhost:3000/video/playurl?bvid=BV1xx411c7mD&cid=123456&platform=bilibili"
```

## 📖 接口规范

所有接口都需要添加 `platform` 参数来指定平台：

- `platform=netease` - 网易云音乐
- `platform=qqmusic` - QQ音乐
- `platform=kugou` - 酷狗音乐
- `platform=bilibili` - Bilibili

如果不指定 platform，默认使用网易云音乐。

## 🔗 相关链接

- [GitHub 仓库](https://github.com/tlyanyu/multiPlatformMusicApi)
- [问题反馈](https://github.com/tlyanyu/multiPlatformMusicApi/issues)
- [NeteaseCloudMusicApi 文档](https://neteasecloudmusicapi.js.org/)

## ⚠️ 免责声明

- 本项目仅供学习交流使用，请勿用于商业用途
- 所有音乐版权归原平台所有
- 使用本项目所造成的一切后果由使用者自行承担
