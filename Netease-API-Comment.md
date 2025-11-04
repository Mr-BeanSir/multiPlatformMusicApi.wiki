# 网易云音乐 API - 评论相关

评论相关接口，包含歌曲、专辑、歌单、MV等各类资源的评论功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/comment/music` | 歌曲评论 | ❌ |
| `/comment/album` | 专辑评论 | ❌ |
| `/comment/playlist` | 歌单评论 | ❌ |
| `/comment/mv` | MV评论 | ❌ |
| `/comment/video` | 视频评论 | ❌ |
| `/comment/dj` | 电台评论 | ❌ |
| `/comment/hot` | 热门评论 | ❌ |
| `/comment/new` | 最新评论 | ❌ |
| `/comment/floor` | 楼层评论 | ❌ |
| `/comment/like` | 点赞评论 | ✅ |

---

## `/comment/music` - 歌曲评论

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌曲ID
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0
- `before` - 分页参数，取上一页最后一项的time

**请求示例：**
```bash
curl "http://localhost:3000/comment/music?id=186016&platform=netease"
```

---

## `/comment/album` - 专辑评论

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 专辑ID
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/comment/album?id=32311&platform=netease"
```

---

## `/comment/playlist` - 歌单评论

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌单ID
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/comment/playlist?id=705123491&platform=netease"
```

---

## `/comment/mv` - MV评论

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - MV ID
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/comment/mv?id=5436712&platform=netease"
```

---

## `/comment/hot` - 热门评论

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 资源ID
- `type` - 资源类型
  - 0: 歌曲
  - 1: MV
  - 2: 歌单
  - 3: 专辑
  - 4: 电台
  - 5: 视频
  - 6: 动态
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/comment/hot?id=186016&type=0&platform=netease"
```

---

## `/comment/new` - 最新评论

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 资源ID
- `type` - 资源类型（同上）
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/comment/new?id=186016&type=0&platform=netease"
```

---

## `/comment/floor` - 楼层评论

**请求参数：**
- `platform` - 固定值 `netease`
- `parentCommentId` - 评论ID
- `id` - 资源ID
- `type` - 资源类型
- `limit` - 返回数量，默认20
- `time` - 分页参数

**请求示例：**
```bash
curl "http://localhost:3000/comment/floor?parentCommentId=1438569889&id=29764564&type=0&platform=netease"
```

---

## `/comment/like` - 点赞评论

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 资源ID
- `cid` - 评论ID
- `t` - 1为点赞，0为取消点赞
- `type` - 资源类型

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/comment/like?id=29764564&cid=12840183&t=1&type=0&platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [搜索相关](Netease-API-Search) | [歌曲相关](Netease-API-Song) | [用户相关](Netease-API-User)

