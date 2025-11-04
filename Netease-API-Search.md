# 网易云音乐 API - 搜索相关

搜索相关接口，包含综合搜索、云搜索、热搜列表、搜索建议等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/search` | 综合搜索 | ❌ |
| `/cloudsearch` | 云搜索（推荐） | ❌ |
| `/search/hot` | 热搜列表（简略） | ❌ |
| `/search/hot/detail` | 热搜列表（详细） | ❌ |
| `/search/suggest` | 搜索建议 | ❌ |
| `/search/default` | 默认搜索关键词 | ❌ |
| `/search/multimatch` | 多重匹配 | ❌ |
| `/search/match` | 搜索匹配 | ❌ |

---

## `/search` - 综合搜索

搜索歌曲、专辑、歌手、歌单、用户、MV、歌词、电台、视频等内容。

**请求参数：**
- `platform` - 固定值 `netease`
- `keywords` - 搜索关键词
- `type` - 搜索类型，可选值：
  - `1` - 单曲（默认）
  - `10` - 专辑
  - `100` - 歌手
  - `1000` - 歌单
  - `1002` - 用户
  - `1004` - MV
  - `1006` - 歌词
  - `1009` - 电台
  - `1014` - 视频
  - `2000` - 声音
- `limit` - 返回数量，默认30
- `offset` - 偏移数量，默认0

**请求示例：**
```bash
# 搜索单曲
curl "http://localhost:3000/search?keywords=海阔天空&platform=netease"

# 搜索专辑
curl "http://localhost:3000/search?keywords=范特西&type=10&platform=netease"

# 搜索歌手
curl "http://localhost:3000/search?keywords=周杰伦&type=100&platform=netease"

# 搜索歌单
curl "http://localhost:3000/search?keywords=华语流行&type=1000&limit=20&platform=netease"
```

---

## `/cloudsearch` - 云搜索（推荐）

云搜索接口，推荐使用，功能更强大。

**请求参数：**
- `platform` - 固定值 `netease`
- `keywords` - 搜索关键词
- `type` - 搜索类型（同上）
- `limit` - 返回数量，默认30
- `offset` - 偏移数量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/cloudsearch?keywords=周杰伦&platform=netease"
```

---

## `/search/hot` - 热搜列表（简略）

获取简略的热搜列表。

**请求参数：**
- `platform` - 固定值 `netease`

**请求示例：**
```bash
curl "http://localhost:3000/search/hot?platform=netease"
```

---

## `/search/hot/detail` - 热搜列表（详细）

获取详细的热搜列表，包含封面、描述等信息。

**请求参数：**
- `platform` - 固定值 `netease`

**请求示例：**
```bash
curl "http://localhost:3000/search/hot/detail?platform=netease"
```

---

## `/search/suggest` - 搜索建议

根据关键词获取搜索建议。

**请求参数：**
- `platform` - 固定值 `netease`
- `keywords` - 搜索关键词
- `type` - 搜索类型（可选）

**请求示例：**
```bash
curl "http://localhost:3000/search/suggest?keywords=周杰&platform=netease"
```

---

## `/search/default` - 默认搜索关键词

获取默认的搜索关键词。

**请求参数：**
- `platform` - 固定值 `netease`

**请求示例：**
```bash
curl "http://localhost:3000/search/default?platform=netease"
```

---

## `/search/multimatch` - 多重匹配

多重匹配搜索，返回多种类型的结果。

**请求参数：**
- `platform` - 固定值 `netease`
- `keywords` - 搜索关键词

**请求示例：**
```bash
curl "http://localhost:3000/search/multimatch?keywords=周杰伦&platform=netease"
```

---

## `/search/match` - 搜索匹配

搜索匹配接口。

**请求参数：**
- `platform` - 固定值 `netease`
- `keywords` - 搜索关键词

**请求示例：**
```bash
curl "http://localhost:3000/search/match?keywords=周杰伦&platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [网易云音乐 API - 歌曲相关](Netease-API-Song)
- [网易云音乐 API - 专辑相关](Netease-API-Album)
- [网易云音乐 API - 歌手相关](Netease-API-Artist)
- [网易云音乐 API - 歌单相关](Netease-API-Playlist)
