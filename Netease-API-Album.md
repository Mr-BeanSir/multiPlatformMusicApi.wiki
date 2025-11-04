# 网易云音乐 API - 专辑相关

专辑相关接口，包含专辑详情、新碟上架、收藏等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/album` | 获取专辑内容 | ❌ |
| `/album/detail` | 获取专辑详情 | ❌ |
| `/album/detail/dynamic` | 专辑详情动态信息 | ❌ |
| `/album/new` | 全部新碟 | ❌ |
| `/album/newest` | 最新专辑 | ❌ |
| `/album/list` | 专辑列表 | ❌ |
| `/album/sub` | 收藏/取消收藏专辑 | ✅ |
| `/album/sublist` | 已收藏专辑列表 | ✅ |
| `/top/album` | 热门专辑 | ❌ |

---

## `/album` - 获取专辑内容

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 专辑ID

**请求示例：**
```bash
curl "http://localhost:3000/album?id=32311&platform=netease"
```

---

## `/album/detail` - 专辑详情

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 专辑ID

**请求示例：**
```bash
curl "http://localhost:3000/album/detail?id=32311&platform=netease"
```

---

## `/album/new` - 全部新碟

**请求参数：**
- `platform` - 固定值 `netease`
- `area` - 地区，ALL/ZH/EA/KR/JP，默认ALL
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/album/new?area=ZH&platform=netease"
```

---

## `/album/newest` - 最新专辑

**请求示例：**
```bash
curl "http://localhost:3000/album/newest?platform=netease"
```

---

## `/album/sub` - 收藏/取消收藏专辑

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 专辑ID
- `t` - 1为收藏，其他为取消

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/album/sub?id=32311&t=1&platform=netease"
```

---

## `/album/sublist` - 已收藏专辑列表

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `limit` - 返回数量，默认25
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/album/sublist?platform=netease"
```

---

## `/top/album` - 热门专辑

**请求参数：**
- `platform` - 固定值 `netease`
- `limit` - 返回数量，默认50
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/top/album?platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [搜索相关](Netease-API-Search) | [歌曲相关](Netease-API-Song) | [歌手相关](Netease-API-Artist) | [歌单相关](Netease-API-Playlist)

