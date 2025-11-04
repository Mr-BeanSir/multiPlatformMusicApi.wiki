# 酷狗音乐 API - 歌单相关

歌单相关接口，包含歌单详情、创建、删除、添加歌曲等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/playlist/detail` | 获取歌单详情 | ❌ |
| `/playlist/track/all` | 获取歌单所有歌曲 | ❌ |
| `/playlist/add` | 创建歌单 | ✅ |
| `/playlist/del` | 删除歌单 | ✅ |
| `/playlist/tracks/add` | 添加歌曲到歌单 | ✅ |
| `/playlist/tracks/del` | 从歌单删除歌曲 | ✅ |
| `/playlist/similar` | 相似歌单 | ❌ |
| `/playlist/tags` | 歌单标签 | ❌ |
| `/top/playlist` | 热门歌单 | ❌ |

---

## `/playlist/detail` - 获取歌单详情

获取歌单的详细信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `ids` - 歌单ID（specialid）

**请求示例：**
```bash
curl "http://localhost:3000/playlist/detail?ids=12345&platform=kugou"
```

**返回数据包含：**
- 歌单名称
- 歌单封面
- 创建者信息
- 播放次数
- 收藏次数
- 歌曲列表预览

---

## `/playlist/track/all` - 获取歌单所有歌曲

获取歌单中的所有歌曲。

**请求参数：**
- `platform` - 固定值 `kugou`
- `ids` - 歌单ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/playlist/track/all?ids=12345&platform=kugou"
```

---

## `/playlist/add` - 创建歌单

创建新的歌单，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `name` - 歌单名称
- `token` - 用户token
- `userid` - 用户ID

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/playlist/add?name=我的歌单&token=xxx&userid=123456&platform=kugou"
```

---

## `/playlist/del` - 删除歌单

删除指定的歌单，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `specialid` - 歌单ID
- `token` - 用户token
- `userid` - 用户ID

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/playlist/del?specialid=12345&token=xxx&userid=123456&platform=kugou"
```

---

## `/playlist/tracks/add` - 添加歌曲到歌单

将歌曲添加到歌单中，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `specialid` - 歌单ID
- `hash` - 歌曲hash（支持多个，用逗号分隔）
- `token` - 用户token
- `userid` - 用户ID

**请求示例：**
```bash
# 添加单首歌曲
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/playlist/tracks/add?specialid=12345&hash=XXXXX&token=xxx&userid=123456&platform=kugou"

# 添加多首歌曲
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/playlist/tracks/add?specialid=12345&hash=XXXXX,YYYYY,ZZZZZ&token=xxx&userid=123456&platform=kugou"
```

---

## `/playlist/tracks/del` - 从歌单删除歌曲

从歌单中删除歌曲，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `specialid` - 歌单ID
- `hash` - 歌曲hash（支持多个，用逗号分隔）
- `token` - 用户token
- `userid` - 用户ID

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/playlist/tracks/del?specialid=12345&hash=XXXXX&token=xxx&userid=123456&platform=kugou"
```

---

## `/playlist/similar` - 相似歌单

获取与指定歌单相似的其他歌单。

**请求参数：**
- `platform` - 固定值 `kugou`
- `specialid` - 歌单ID

**请求示例：**
```bash
curl "http://localhost:3000/playlist/similar?specialid=12345&platform=kugou"
```

---

## `/playlist/tags` - 歌单标签

获取歌单分类标签。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/playlist/tags?platform=kugou"
```

**返回数据：**
所有可用的歌单分类标签列表。

---

## `/top/playlist` - 热门歌单

获取热门歌单列表。

**请求参数：**
- `platform` - 固定值 `kugou`
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/top/playlist?platform=kugou"
```

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 搜索相关](KuGou-API-Search)
- [酷狗音乐 API - 歌曲相关](KuGou-API-Song)
- [酷狗音乐 API - 用户相关](KuGou-API-User)
- [认证说明](Authentication)

