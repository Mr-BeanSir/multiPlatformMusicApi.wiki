# 网易云音乐 API - 歌手相关

歌手相关接口，包含歌手详情、专辑、歌曲、MV、收藏等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/artists` | 歌手单曲 | ❌ |
| `/artist/detail` | 歌手详情 | ❌ |
| `/artist/album` | 歌手专辑列表 | ❌ |
| `/artist/songs` | 歌手全部歌曲 | ❌ |
| `/artist/mv` | 歌手MV | ❌ |
| `/artist/desc` | 歌手描述 | ❌ |
| `/artist/list` | 歌手分类列表 | ❌ |
| `/artist/sub` | 收藏/取消收藏歌手 | ✅ |
| `/artist/sublist` | 收藏的歌手列表 | ✅ |
| `/top/artists` | 热门歌手 | ❌ |

---

## `/artists` - 歌手单曲

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌手ID

**请求示例：**
```bash
curl "http://localhost:3000/artists?id=6452&platform=netease"
```

---

## `/artist/detail` - 歌手详情

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌手ID

**请求示例：**
```bash
curl "http://localhost:3000/artist/detail?id=6452&platform=netease"
```

---

## `/artist/album` - 歌手专辑列表

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌手ID
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/artist/album?id=6452&platform=netease"
```

---

## `/artist/songs` - 歌手全部歌曲

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌手ID
- `order` - 排序，hot(热门)/time(时间)，默认hot
- `limit` - 返回数量，默认50
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/artist/songs?id=6452&order=hot&platform=netease"
```

---

## `/artist/mv` - 歌手MV

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌手ID
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/artist/mv?id=6452&platform=netease"
```

---

## `/artist/list` - 歌手分类列表

**请求参数：**
- `platform` - 固定值 `netease`
- `type` - -1(全部)/1(男)/2(女)/3(乐队)
- `area` - -1(全部)/7(华语)/96(欧美)/8(日本)/16(韩国)/0(其他)
- `initial` - 首字母，a-z/热门
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/artist/list?type=1&area=7&initial=b&platform=netease"
```

---

## `/artist/sub` - 收藏/取消收藏歌手

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌手ID
- `t` - 1为收藏，其他为取消

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/artist/sub?id=6452&t=1&platform=netease"
```

---

## `/artist/sublist` - 收藏的歌手列表

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `limit` - 返回数量，默认25
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/artist/sublist?platform=netease"
```

---

## `/top/artists` - 热门歌手

**请求参数：**
- `platform` - 固定值 `netease`
- `limit` - 返回数量，默认50
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/top/artists?platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [搜索相关](Netease-API-Search) | [歌曲相关](Netease-API-Song) | [专辑相关](Netease-API-Album) | [歌单相关](Netease-API-Playlist)

