# 网易云音乐 API - 歌曲相关

歌曲相关接口，包含歌曲详情、歌词、播放地址、喜欢音乐等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/song/detail` | 获取歌曲详情 | ❌ |
| `/song/url` | 获取歌曲播放地址 | ❌ |
| `/song/url/v1` | 获取歌曲播放地址V1 | ❌ |
| `/lyric` | 获取歌词 | ❌ |
| `/check/music` | 检查音乐是否可用 | ❌ |
| `/like` | 喜欢音乐 | ✅ |
| `/likelist` | 喜欢音乐列表 | ✅ |

---

## `/song/detail` - 获取歌曲详情

获取单个或多个歌曲的详细信息。

**请求参数：**
- `platform` - 固定值 `netease`
- `ids` - 歌曲ID，多个用逗号分隔

**请求示例：**
```bash
# 单个歌曲
curl "http://localhost:3000/song/detail?ids=347230&platform=netease"

# 多个歌曲
curl "http://localhost:3000/song/detail?ids=347230,27867140&platform=netease"
```

---

## `/song/url` - 获取歌曲播放地址

获取歌曲的播放URL。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌曲ID
- `br` - 码率，可选值：
  - `128000` - 标准
  - `192000` - 较高
  - `320000` - 极高
  - `999000` - 无损
  - `1999000` - Hi-Res

**请求示例：**
```bash
# 标准音质
curl "http://localhost:3000/song/url?id=347230&platform=netease"

# 无损音质
curl "http://localhost:3000/song/url?id=347230&br=999000&platform=netease"
```

---

## `/song/url/v1` - 获取歌曲播放地址V1

获取歌曲播放地址的新版接口。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌曲ID
- `level` - 音质等级，可选值：
  - `standard` - 标准
  - `higher` - 较高
  - `exhigh` - 极高
  - `lossless` - 无损
  - `hires` - Hi-Res
  - `jyeffect` - 高清环绕声
  - `sky` - 沉浸环绕声
  - `jymaster` - 超清母带

**请求示例：**
```bash
curl "http://localhost:3000/song/url/v1?id=347230&level=lossless&platform=netease"
```

---

## `/lyric` - 获取歌词

获取歌曲的歌词信息。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌曲ID

**请求示例：**
```bash
curl "http://localhost:3000/lyric?id=347230&platform=netease"
```

**返回数据包含：**
- 原文歌词
- 翻译歌词
- 罗马音歌词
- 逐字歌词

---

## `/check/music` - 检查音乐是否可用

检查音乐是否可用，是否需要付费等。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌曲ID
- `br` - 码率（可选）

**请求示例：**
```bash
curl "http://localhost:3000/check/music?id=347230&platform=netease"
```

---

## `/like` - 喜欢音乐

喜欢或取消喜欢音乐，需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌曲ID
- `like` - 是否喜欢，`true` 或 `false`

**请求示例：**
```bash
# 喜欢音乐
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/like?id=347230&like=true&platform=netease"

# 取消喜欢
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/like?id=347230&like=false&platform=netease"
```

---

## `/likelist` - 喜欢音乐列表

获取用户喜欢的音乐列表，需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `uid` - 用户ID

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/likelist?uid=123456&platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [网易云音乐 API - 搜索相关](Netease-API-Search)
- [网易云音乐 API - 专辑相关](Netease-API-Album)
- [网易云音乐 API - 歌单相关](Netease-API-Playlist)
- [认证说明](Authentication)
