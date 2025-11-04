# 酷狗音乐 API - 歌曲相关

歌曲相关接口，包含音频信息、播放地址、歌词、高潮部分等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/audio` | 获取音频信息 | ❌ |
| `/song/url` | 获取歌曲播放地址 | ❌* |
| `/song/url/new` | 获取歌曲播放地址（新版） | ❌* |
| `/lyric` | 获取歌词 | ❌ |
| `/song/climax` | 获取歌曲高潮部分 | ❌ |
| `/audio/related` | 获取相关音频 | ❌ |
| `/audio/accompany/matching` | 获取伴奏匹配信息 | ❌ |
| `/audio/ktv/total` | 获取K歌数量 | ❌ |
| `/kmr/audio/mv` | 获取音乐MV | ❌ |
| `/song/ranking` | 获取歌曲排行信息 | ❌ |
| `/song/ranking/filter` | 获取歌曲排行筛选 | ❌ |
| `/krm/audio` | 获取KRM音频信息 | ❌ |

> \* 高品质音频需要VIP会员

---

## `/audio` - 获取音频信息

获取歌曲的音频详细信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash（支持多个，用逗号分隔）
- `token` - 用户token（可选）
- `userid` - 用户ID（可选）
- `dfid` - 设备ID（可选）

**请求示例：**
```bash
# 单个歌曲
curl "http://localhost:3000/audio?hash=XXXXX&platform=kugou"

# 多个歌曲
curl "http://localhost:3000/audio?hash=XXXXX,YYYYY,ZZZZZ&platform=kugou"
```

**注意事项：**
- hash是酷狗音乐歌曲的唯一标识
- 支持批量查询，用逗号分隔多个hash

---

## `/song/url` - 获取歌曲播放地址

获取歌曲的播放URL，支持多种音质和魔法音乐。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash
- `album_id` - 专辑ID（可选）
- `album_audio_id` - 专辑音频ID（可选）
- `quality` - 音质，可选值：
  - `128` - 标准音质（默认）
  - `320` - 高品质
  - `flac` - 无损
  - `piano` - 魔法音乐-钢琴
  - `acappella` - 魔法音乐-人声
  - `subwoofer` - 魔法音乐-乐器
  - `ancient` - 魔法音乐-尤克里里
  - `dj` - 魔法音乐-DJ
- `free_part` - 是否返回试听部分，默认0

**请求示例：**
```bash
# 获取标准音质
curl "http://localhost:3000/song/url?hash=XXXXX&platform=kugou"

# 获取高品质
curl "http://localhost:3000/song/url?hash=XXXXX&quality=320&platform=kugou"

# 获取无损
curl "http://localhost:3000/song/url?hash=XXXXX&quality=flac&platform=kugou"

# 获取钢琴版本
curl "http://localhost:3000/song/url?hash=XXXXX&quality=piano&platform=kugou"
```

**特色功能 - 魔法音乐：**
- `piano` - 钢琴伴奏
- `acappella` - 人声分离
- `subwoofer` - 乐器演奏
- `ancient` - 尤克里里
- `dj` - DJ混音

---

## `/song/url/new` - 获取歌曲播放地址（新版）

新版歌曲播放地址获取接口，支持更多功能。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash
- `album_audio_id` - 专辑音频ID（可选）
- `quality` - 音质（同上）
- `token` - 用户token（高品质需要）
- `userid` - 用户ID（高品质需要）
- `vip_token` - VIP token（高品质需要）
- `vip_type` - VIP类型（可选）
- `free_part` - 是否返回试听部分

**请求示例：**
```bash
curl "http://localhost:3000/song/url/new?hash=XXXXX&platform=kugou"
```

**注意事项：**
- 新版接口支持更多音质选项
- 高品质音频需要VIP会员认证

---

## `/lyric` - 获取歌词

获取歌曲的歌词内容。

**请求参数：**
- `platform` - 固定值 `kugou`
- `id` - 歌词ID
- `accesskey` - 访问密钥
- `client` - 客户端类型，默认`android`
- `fmt` - 格式，可选值：
  - `krc` - KRC格式（默认）
  - `lrc` - LRC格式
- `decode` - 是否解码，默认false

**请求示例：**
```bash
curl "http://localhost:3000/lyric?id=XXXXX&accesskey=YYYYY&platform=kugou"
```

**返回数据：**
- 歌词内容（base64编码）
- 如果设置`decode=true`，返回解码后的歌词

---

## `/song/climax` - 获取歌曲高潮部分

获取歌曲的高潮部分时间信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash（支持多个，用逗号分隔）

**请求示例：**
```bash
# 单个歌曲
curl "http://localhost:3000/song/climax?hash=XXXXX&platform=kugou"

# 多个歌曲
curl "http://localhost:3000/song/climax?hash=XXXXX,YYYYY&platform=kugou"
```

**返回数据：**
高潮部分的起始和结束时间点。

---

## `/audio/related` - 获取相关音频

获取与指定音频相关的其他音频列表。

**请求参数：**
- `platform` - 固定值 `kugou`
- `album_audio_id` - 专辑音频ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30
- `show_detail` - 是否显示详情，0或1
- `show_type` - 显示类型，默认0
- `sort` - 排序方式，可选值：
  - `all` - 全部
  - `hot` - 热门
  - `new` - 最新
- `type` - 类型，默认0

**请求示例：**
```bash
curl "http://localhost:3000/audio/related?album_audio_id=12345&platform=kugou"
```

---

## `/audio/accompany/matching` - 获取伴奏匹配信息

获取歌曲的伴奏信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash
- `mixId` - 混音ID（可选）
- `fileName` - 文件名（可选）

**请求示例：**
```bash
curl "http://localhost:3000/audio/accompany/matching?hash=XXXXX&platform=kugou"
```

---

## `/audio/ktv/total` - 获取K歌数量

获取歌曲的K歌总数量。

**请求参数：**
- `platform` - 固定值 `kugou`
- `songId` - 歌曲ID
- `songHash` - 歌曲hash
- `singerName` - 歌手名称

**请求示例：**
```bash
curl "http://localhost:3000/audio/ktv/total?songId=123&songHash=XXXXX&singerName=歌手名&platform=kugou"
```

---

## `/kmr/audio/mv` - 获取音乐MV

根据音频ID获取对应的MV信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `album_audio_id` - 专辑音频ID（支持多个，用逗号分隔）
- `fields` - 返回字段（可选）

**请求示例：**
```bash
# 单个音频
curl "http://localhost:3000/kmr/audio/mv?album_audio_id=12345&platform=kugou"

# 多个音频
curl "http://localhost:3000/kmr/audio/mv?album_audio_id=12345,67890&platform=kugou"
```

---

## `/song/ranking` - 获取歌曲排行信息

获取歌曲的排行榜信息和成绩单。

**请求参数：**
- `platform` - 固定值 `kugou`
- `album_audio_id` - 专辑音频ID

**请求示例：**
```bash
curl "http://localhost:3000/song/ranking?album_audio_id=12345&platform=kugou"
```

---

## `/song/ranking/filter` - 获取歌曲排行筛选

获取歌曲排行榜的筛选结果。

**请求参数：**
- `platform` - 固定值 `kugou`
- `album_audio_id` - 专辑音频ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/song/ranking/filter?album_audio_id=12345&page=1&pagesize=20&platform=kugou"
```

---

## `/krm/audio` - 获取KRM音频信息

获取KRM格式的音频详细信息（包含歌手/专辑/歌曲信息）。

**请求参数：**
- `platform` - 固定值 `kugou`
- `album_audio_id` - 专辑音频ID（支持多个，用逗号分隔）
- `fields` - 返回字段，默认`base`

**请求示例：**
```bash
# 单个音频
curl "http://localhost:3000/krm/audio?album_audio_id=12345&platform=kugou"

# 多个音频，指定返回字段
curl "http://localhost:3000/krm/audio?album_audio_id=12345,67890&fields=base&platform=kugou"
```

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 搜索相关](KuGou-API-Search)
- [酷狗音乐 API - 专辑相关](KuGou-API-Album)
- [酷狗音乐 API - 歌手相关](KuGou-API-Artist)
- [认证说明](Authentication)

