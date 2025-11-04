# 酷狗音乐 API - 评论相关

评论相关接口，包含音乐评论、专辑评论、歌单评论等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/comment/music` | 获取音乐评论 | ❌ |
| `/comment/album` | 获取专辑评论 | ❌ |
| `/comment/playlist` | 获取歌单评论 | ❌ |
| `/comment/count` | 获取评论数量 | ❌ |
| `/comment/floor` | 获取楼层评论 | ❌ |
| `/comment/music/classify` | 评论分类 | ❌ |
| `/comment/music/hotword` | 评论热词 | ❌ |

---

## `/comment/music` - 获取音乐评论

获取歌曲的评论列表。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl "http://localhost:3000/comment/music?hash=XXXXX&platform=kugou"
```

**返回数据包含：**
- 评论列表
- 用户信息
- 点赞数
- 回复数
- 评论时间

---

## `/comment/album` - 获取专辑评论

获取专辑的评论列表。

**请求参数：**
- `platform` - 固定值 `kugou`
- `albumid` - 专辑ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl "http://localhost:3000/comment/album?albumid=12345&platform=kugou"
```

---

## `/comment/playlist` - 获取歌单评论

获取歌单的评论列表。

**请求参数：**
- `platform` - 固定值 `kugou`
- `specialid` - 歌单ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl "http://localhost:3000/comment/playlist?specialid=12345&platform=kugou"
```

---

## `/comment/count` - 获取评论数量

获取指定资源的评论总数。

**请求参数：**
- `platform` - 固定值 `kugou`
- `type` - 资源类型（song/album/playlist）
- `id` - 资源ID或hash

**请求示例：**
```bash
# 获取歌曲评论数
curl "http://localhost:3000/comment/count?type=song&id=XXXXX&platform=kugou"

# 获取专辑评论数
curl "http://localhost:3000/comment/count?type=album&id=12345&platform=kugou"
```

---

## `/comment/floor` - 获取楼层评论

获取评论的楼层回复。

**请求参数：**
- `platform` - 固定值 `kugou`
- `commentid` - 评论ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl "http://localhost:3000/comment/floor?commentid=123456&platform=kugou"
```

---

## `/comment/music/classify` - 评论分类

获取音乐评论的分类信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash

**请求示例：**
```bash
curl "http://localhost:3000/comment/music/classify?hash=XXXXX&platform=kugou"
```

**返回数据：**
评论的分类统计信息。

---

## `/comment/music/hotword` - 评论热词

获取音乐评论的热门关键词。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash

**请求示例：**
```bash
curl "http://localhost:3000/comment/music/hotword?hash=XXXXX&platform=kugou"
```

**返回数据：**
评论中的热门词汇和标签。

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 歌曲相关](KuGou-API-Song)
- [酷狗音乐 API - 专辑相关](KuGou-API-Album)
- [酷狗音乐 API - 歌单相关](KuGou-API-Playlist)

