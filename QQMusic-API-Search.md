# QQ音乐 API - 搜索相关

搜索相关接口，包含关键词搜索、热搜榜单、搜索建议等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/search` | 综合搜索 | ❌ |
| `/cloudsearch` | 云搜索 | ❌ |
| `/search/default` | 默认搜索关键词 | ❌ |
| `/search/hot/detail` | 热搜列表 | ❌ |
| `/search/suggest` | 搜索建议 | ❌ |

---

## `/search` - 综合搜索

支持搜索单曲、专辑、歌手、歌单、MV等多种类型。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `keywords` - 搜索关键词
- `type` - 搜索类型，可选值：
  - `1` - 单曲（默认）
  - `10` - 专辑
  - `100` - 歌手
  - `1000` - 歌单
  - `1004` - MV
- `limit` - 返回数量，默认30，**建议不超过30**
- `offset` - 偏移量，默认0

**请求示例：**
```bash
# 搜索单曲
curl "http://localhost:3000/search?keywords=周杰伦&platform=qqmusic"

# 搜索专辑
curl "http://localhost:3000/search?keywords=范特西&type=10&platform=qqmusic"

# 搜索歌手
curl "http://localhost:3000/search?keywords=周杰伦&type=100&platform=qqmusic"

# 搜索歌单
curl "http://localhost:3000/search?keywords=华语流行&type=1000&limit=20&platform=qqmusic"

# 搜索MV
curl "http://localhost:3000/search?keywords=告白气球&type=1004&platform=qqmusic"
```

**注意事项：**
- `limit` 参数建议不要超过30，否则可能返回空结果
- 使用 `songmid` 而非 `songid` 获取歌曲详细信息

---

## `/cloudsearch` - 云搜索

云搜索接口，功能与 `/search` 完全相同。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `keywords` - 搜索关键词
- `type` - 搜索类型，参考 `/search` 接口
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/cloudsearch?keywords=周杰伦&platform=qqmusic"
```

---

## `/search/default` - 默认搜索关键词

获取搜索框的默认关键词提示。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/search/default?platform=qqmusic"
```

**返回示例：**
```json
{
  "data": {
    "showKeyword": "搜索音乐",
    "realkeyword": "搜索音乐"
  }
}
```

---

## `/search/hot/detail` - 热搜列表

获取当前热门搜索关键词列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/search/hot/detail?platform=qqmusic"
```

**返回数据包含：**
- `searchWord` - 热搜关键词
- `score` - 热度分数
- `source` - 来源
- `content` - 描述内容
- `iconUrl` - 图标URL
- `iconType` - 图标类型

---

## `/search/suggest` - 搜索建议

根据输入的关键词获取搜索建议，支持单曲、歌手、专辑、MV等类型。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `keywords` - 搜索关键词

**请求示例：**
```bash
curl "http://localhost:3000/search/suggest?keywords=周杰&platform=qqmusic"
```

**返回数据包含：**
- `order` - 返回数据类型顺序数组
- `songs` - 歌曲建议列表
- `artists` - 歌手建议列表
- `albums` - 专辑建议列表
- `mv` - MV建议列表

---

## 🔗 相关文档

- [QQ音乐 API 概览](QQMusic-API-Overview)
- [QQ音乐 API - 歌曲相关](QQMusic-API-Song)
- [QQ音乐 API - 专辑相关](QQMusic-API-Album)
- [QQ音乐 API - 歌手相关](QQMusic-API-Artist)
- [QQ音乐 API - 歌单相关](QQMusic-API-Playlist)
- [QQ音乐 API - MV相关](QQMusic-API-MV)

