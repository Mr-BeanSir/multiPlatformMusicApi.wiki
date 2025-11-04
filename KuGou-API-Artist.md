# 酷狗音乐 API - 歌手相关

歌手相关接口，包含歌手详情、专辑、音频、视频、关注等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/artist/detail` | 获取歌手详情 | ❌ |
| `/artist/albums` | 获取歌手专辑列表 | ❌ |
| `/artist/audios` | 获取歌手音频列表 | ❌ |
| `/artist/videos` | 获取歌手视频列表 | ❌ |
| `/artist/follow` | 关注歌手 | ✅ |
| `/artist/unfollow` | 取消关注歌手 | ✅ |
| `/artist/honour` | 获取歌手荣誉 | ❌ |
| `/singer/list` | 歌手列表 | ❌ |
| `/artist/follow/newsongs` | 关注歌手的新歌 | ✅ |

---

## `/artist/detail` - 获取歌手详情

获取歌手的详细信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `singerid` - 歌手ID

**请求示例：**
```bash
curl "http://localhost:3000/artist/detail?singerid=12345&platform=kugou"
```

**返回数据包含：**
- 歌手名称
- 歌手头像
- 歌手简介
- 粉丝数
- 歌曲数
- 专辑数

---

## `/artist/albums` - 获取歌手专辑列表

获取歌手的所有专辑。

**请求参数：**
- `platform` - 固定值 `kugou`
- `singerid` - 歌手ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/artist/albums?singerid=12345&platform=kugou"
```

---

## `/artist/audios` - 获取歌手音频列表

获取歌手的所有歌曲。

**请求参数：**
- `platform` - 固定值 `kugou`
- `singerid` - 歌手ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30
- `sorttype` - 排序类型（可选）

**请求示例：**
```bash
curl "http://localhost:3000/artist/audios?singerid=12345&platform=kugou"
```

---

## `/artist/videos` - 获取歌手视频列表

获取歌手的MV和视频作品。

**请求参数：**
- `platform` - 固定值 `kugou`
- `singerid` - 歌手ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl "http://localhost:3000/artist/videos?singerid=12345&platform=kugou"
```

---

## `/artist/follow` - 关注歌手

关注指定歌手，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `singerid` - 歌手ID
- `token` - 用户token
- `userid` - 用户ID

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/artist/follow?singerid=12345&token=xxx&userid=123456&platform=kugou"
```

---

## `/artist/unfollow` - 取消关注歌手

取消关注歌手，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `singerid` - 歌手ID
- `token` - 用户token
- `userid` - 用户ID

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/artist/unfollow?singerid=12345&token=xxx&userid=123456&platform=kugou"
```

---

## `/artist/honour` - 获取歌手荣誉

获取歌手的荣誉和成就。

**请求参数：**
- `platform` - 固定值 `kugou`
- `singerid` - 歌手ID

**请求示例：**
```bash
curl "http://localhost:3000/artist/honour?singerid=12345&platform=kugou"
```

---

## `/singer/list` - 歌手列表

获取歌手分类列表。

**请求参数：**
- `platform` - 固定值 `kugou`
- `classid` - 分类ID（可选）
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/singer/list?platform=kugou"
```

---

## `/artist/follow/newsongs` - 关注歌手的新歌

获取已关注歌手的最新歌曲，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `token` - 用户token
- `userid` - 用户ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/artist/follow/newsongs?token=xxx&userid=123456&platform=kugou"
```

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 搜索相关](KuGou-API-Search)
- [酷狗音乐 API - 歌曲相关](KuGou-API-Song)
- [酷狗音乐 API - 专辑相关](KuGou-API-Album)
- [认证说明](Authentication)

