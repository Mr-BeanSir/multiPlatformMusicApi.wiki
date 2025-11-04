# 酷狗音乐 API - 搜索相关

搜索相关接口，包含综合搜索、混合搜索、歌词搜索、热搜等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/search` | 综合搜索 | ❌ |
| `/search/mixed` | 混合搜索 | ❌ |
| `/search/complex` | 复杂搜索 | ❌ |
| `/search/lyric` | 歌词搜索 | ❌ |
| `/search/default` | 默认搜索关键词 | ❌ |
| `/search/hot` | 热搜列表 | ❌ |
| `/search/suggest` | 搜索建议 | ❌ |

---

## `/search` - 综合搜索

支持多种类型的搜索（歌曲、专辑、歌手、歌单、歌词、MV）。

**请求参数：**
- `platform` - 固定值 `kugou`
- `keywords` - 搜索关键词
- `type` - 搜索类型，可选值：
  - `song` - 歌曲（默认）
  - `album` - 专辑
  - `author` - 歌手
  - `special` - 歌单
  - `lyric` - 歌词
  - `mv` - MV
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
# 搜索歌曲
curl "http://localhost:3000/search?keywords=周杰伦&platform=kugou"

# 搜索专辑
curl "http://localhost:3000/search?keywords=范特西&type=album&platform=kugou"

# 搜索歌手
curl "http://localhost:3000/search?keywords=周杰伦&type=author&platform=kugou"

# 搜索歌单
curl "http://localhost:3000/search?keywords=华语流行&type=special&pagesize=20&platform=kugou"

# 搜索MV
curl "http://localhost:3000/search?keywords=告白气球&type=mv&platform=kugou"
```

**注意事项：**
- 不同类型的搜索结果格式不同
- 建议合理设置pagesize，避免返回数据过大

---

## `/search/mixed` - 混合搜索

高级混合搜索，返回多种类型的综合结果。

**请求参数：**
- `platform` - 固定值 `kugou`
- `keyword` - 搜索关键词

**请求示例：**
```bash
curl "http://localhost:3000/search/mixed?keyword=周杰伦&platform=kugou"
```

**返回数据包含：**
混合搜索会返回歌曲、专辑、歌手、歌单等多种类型的结果。

---

## `/search/complex` - 复杂搜索

复杂条件搜索接口。

**请求参数：**
- `platform` - 固定值 `kugou`
- `keywords` - 搜索关键词
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/search/complex?keywords=周杰伦&page=1&pagesize=20&platform=kugou"
```

---

## `/search/lyric` - 歌词搜索

搜索歌词内容。

**请求参数：**
- `platform` - 固定值 `kugou`
- `keywords` - 搜索关键词
- `hash` - 歌曲hash（可选）
- `album_audio_id` - 专辑音频ID（可选）
- `man` - 是否人工审核，可选值：`yes`/`no`，默认`no`

**请求示例：**
```bash
# 基础歌词搜索
curl "http://localhost:3000/search/lyric?keywords=青花瓷&platform=kugou"

# 指定歌曲hash搜索
curl "http://localhost:3000/search/lyric?keywords=青花瓷&hash=XXXXX&platform=kugou"
```

**返回数据包含：**
- 歌词文本内容
- 匹配的歌曲信息

---

## `/search/default` - 默认搜索关键词

获取推荐的默认搜索关键词。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID（可选）
- `vip_type` - VIP类型（可选）

**请求示例：**
```bash
curl "http://localhost:3000/search/default?platform=kugou"
```

**返回数据：**
推荐的搜索关键词和热门标签。

---

## `/search/hot` - 热搜列表

获取当前热门搜索关键词列表。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/search/hot?platform=kugou"
```

**返回数据包含：**
- 热搜关键词列表
- 热度排名
- 相关标签

---

## `/search/suggest` - 搜索建议

根据输入的关键词获取搜索建议。

**请求参数：**
- `platform` - 固定值 `kugou`
- `keywords` - 搜索关键词
- `albumTipCount` - 专辑建议数量，默认10
- `correctTipCount` - 纠错建议数量，默认10
- `mvTipCount` - MV建议数量，默认10
- `musicTipCount` - 音乐建议数量，默认10

**请求示例：**
```bash
# 基础搜索建议
curl "http://localhost:3000/search/suggest?keywords=周杰&platform=kugou"

# 自定义建议数量
curl "http://localhost:3000/search/suggest?keywords=周杰&musicTipCount=20&platform=kugou"
```

**返回数据包含：**
- 音乐建议列表
- 专辑建议列表
- MV建议列表
- 纠错建议

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 歌曲相关](KuGou-API-Song)
- [酷狗音乐 API - 专辑相关](KuGou-API-Album)
- [酷狗音乐 API - 歌手相关](KuGou-API-Artist)
- [酷狗音乐 API - 歌单相关](KuGou-API-Playlist)

