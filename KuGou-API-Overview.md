# 酷狗音乐 API 概览

酷狗音乐平台 API 文档，提供完整的音乐服务接口。

## 📖 简介

酷狗音乐是中国领先的数字音乐服务平台之一，本项目已成功集成151个API模块，支持搜索、播放、歌单、评论等完整功能。

## ✨ 特性

- ✅ **151个API模块** - 覆盖所有主要功能
- ✅ **完整的加密支持** - MD5、SHA1、AES、RSA多种加密方式
- ✅ **双平台模式** - 支持普通版（default）和精简版（lite）
- ✅ **统一缓存管理** - 路由级别的缓存控制
- ✅ **并发控制** - 智能的请求并发管理
- ✅ **完整的日志** - 结构化日志记录

## 🎯 平台标识

在所有请求中使用以下平台标识：
```
platform=kugou
```

## 🔑 认证方式

### Cookie参数

酷狗平台支持以下认证参数：

| 参数 | 说明 | 必需 |
|------|------|:----:|
| `token` | 用户token | 部分接口 |
| `userid` | 用户ID | 部分接口 |
| `dfid` | 设备ID | 可选 |

### 传递方式

**方式1：通过Cookie**
```bash
curl -H "Cookie: token=xxx; userid=123456; dfid=xxx" \
  "http://localhost:3000/user/playlist?platform=kugou"
```

**方式2：通过Query参数**
```bash
curl "http://localhost:3000/user/playlist?token=xxx&userid=123456&dfid=xxx&platform=kugou"
```

## 🎨 平台模式

酷狗支持两种平台模式，通过环境变量设置：

| 模式 | 说明 | 环境变量 |
|------|------|---------|
| `default` | 普通版（默认） | - |
| `lite` | 精简版 | `KUGOU_PLATFORM=lite` |

## 📚 主要功能模块

### 🔍 搜索相关（7个接口）
- 综合搜索（歌曲/歌手/专辑/歌词/MV/歌单）
- 混合搜索
- 复杂搜索
- 热门搜索
- 搜索建议
- 歌词搜索

详见：[酷狗音乐 API - 搜索相关](KuGou-API-Search)

### 🎵 歌曲相关（12个接口）
- 歌曲播放地址
- 音频信息
- 歌词
- 歌曲高潮部分
- 相关音频
- 歌曲排行

详见：[酷狗音乐 API - 歌曲相关](KuGou-API-Song)

### 💿 专辑相关（5个接口）
- 专辑详情
- 专辑信息
- 专辑歌曲
- 专辑商店

详见：[酷狗音乐 API - 专辑相关](KuGou-API-Album)

### 🎤 歌手相关（9个接口）
- 歌手详情
- 歌手专辑
- 歌手音频
- 歌手视频
- 歌手列表
- 关注/取消关注歌手
- 歌手荣誉

详见：[酷狗音乐 API - 歌手相关](KuGou-API-Artist)

### 📋 歌单相关（9个接口）
- 歌单详情
- 歌单标签
- 创建/删除歌单
- 添加/删除歌曲
- 相似歌单
- 歌单全部歌曲

详见：[酷狗音乐 API - 歌单相关](KuGou-API-Playlist)

### 💬 评论相关（7个接口）
- 音乐评论
- 专辑评论
- 歌单评论
- 评论数量
- 热词评论

详见：[酷狗音乐 API - 评论相关](KuGou-API-Comment)

### 👤 用户相关（10个接口）
- 用户详情
- 用户歌单
- 用户关注
- 播放历史
- 收听记录
- VIP详情

详见：[酷狗音乐 API - 用户相关](KuGou-API-User)

### 🔐 登录相关（9个接口）
- 手机号登录
- 二维码登录
- 微信登录
- Token登录

详见：[酷狗音乐 API - 登录相关](KuGou-API-Login)

### 🎁 其他功能
- 场景音乐
- 主题音乐
- 每日推荐
- FM推荐
- AI推荐
- 排行榜
- 视频相关

详见：[酷狗音乐 API - 其他功能](KuGou-API-Other)

## 🔧 技术特性

### ID格式

酷狗音乐使用以下ID格式：

| 类型 | ID字段 | 说明 |
|------|--------|------|
| 歌曲 | `hash` | 歌曲唯一标识（字符串） |
| 专辑 | `albumid` | 专辑ID（数字） |
| 歌手 | `singerid` | 歌手ID（数字） |
| 歌单 | `specialid` | 歌单ID（数字） |

### 加密方式

支持多种加密方式：
- **android** - Android版签名加密（默认）
- **web** - Web版签名加密
- **register** - 注册版签名加密

加密算法：
- MD5
- SHA1
- AES
- RSA

### 缓存配置

路由级别的缓存控制：

```javascript
// 搜索结果缓存10分钟
'search': { enabled: true, ttlMinutes: 10 }

// 歌曲URL缓存30分钟
'song/url': { enabled: true, ttlMinutes: 30 }
```

### API配置

```javascript
{
  timeout: 10000,      // 10秒超时
  retryCount: 3,       // 重试3次
  retryDelay: 1000,    // 重试延迟1秒
  userAgent: 'Android15-1070-11083-46-0-DiscoveryDRADProtocol-wifi'
}
```

## 🚀 快速开始

### 搜索歌曲
```bash
curl "http://localhost:3000/search?keywords=周杰伦&platform=kugou"
```

### 获取歌曲播放地址
```bash
curl "http://localhost:3000/song/url?hash=XXXXX&platform=kugou"
```

### 获取歌单详情
```bash
curl "http://localhost:3000/playlist/detail?ids=12345&platform=kugou"
```

### 获取歌词
```bash
curl "http://localhost:3000/lyric?hash=XXXXX&platform=kugou"
```

## 📖 分类文档

- [搜索相关](KuGou-API-Search) - 搜索、建议、热搜
- [歌曲相关](KuGou-API-Song) - 播放、歌词、排行
- [专辑相关](KuGou-API-Album) - 专辑详情、歌曲列表
- [歌手相关](KuGou-API-Artist) - 歌手信息、作品
- [歌单相关](KuGou-API-Playlist) - 歌单管理
- [评论相关](KuGou-API-Comment) - 评论查看
- [用户相关](KuGou-API-User) - 用户信息、收藏
- [登录相关](KuGou-API-Login) - 各种登录方式
- [其他功能](KuGou-API-Other) - 推荐、排行榜等

## 🔗 相关文档

- [API 总览](API-Overview)
- [认证说明](Authentication)
- [快速开始](Quick-Start)

## 📝 注意事项

1. **Hash格式**：酷狗使用hash作为歌曲唯一标识，不是ID
2. **平台类型**：默认使用普通版，精简版功能可能有差异
3. **认证信息**：部分接口需要登录后的token和userid
4. **请求频率**：建议合理控制请求频率，避免被限流
5. **加密参数**：部分接口需要特定的加密参数

## 💡 最佳实践

1. **使用缓存**：合理利用内置缓存机制，减少重复请求
2. **错误处理**：做好错误处理和重试逻辑
3. **参数验证**：传递正确的参数格式（特别是hash）
4. **Cookie管理**：妥善保管登录凭证
5. **并发控制**：避免并发请求过多

---

**平台版本：** 酷狗音乐
**API数量：** 151个模块
**更新日期：** 2025年11月4日

