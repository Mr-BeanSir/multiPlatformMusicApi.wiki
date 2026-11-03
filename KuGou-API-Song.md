# 酷狗音乐 API - 歌曲相关

歌曲相关接口，包含音频信息、播放地址、歌词、高潮部分等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/audio` | 获取音频信息 | ❌ |
| `/song/url` | 获取歌曲播放地址 | ❌* |
| `/song/url/new` | 获取歌曲播放地址（新版） | ❌* |
| `/song/auth` | 获取歌曲播放授权信息 | ✅ |
| `/song/url/auth` | 使用授权信息获取歌曲播放地址 | ✅ |
| `/song/url/auth/merge` | 聚合获取授权信息和歌曲播放地址 | ✅ |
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

获取歌曲的播放地址。普通音质通常可直接请求；高音质和魔法音乐的可用性取决于歌曲及酷狗账号权限。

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
  - `surnay` - 魔法音乐-唢呐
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
- `subwoofer` - 骨笛
- `ancient` - 尤克里里
- `surnay` - 唢呐
- `dj` - DJ混音

**音质说明：**
- 普通音质可用值包括 `128`、`320`、`flac`、`high`、`viper_atmos`、`viper_clear`、`viper_tape`、`super`。具体可用音质由歌曲和账号权限决定。
- `acappella` 等魔法音乐结果可能是包含多音轨的 MKV 文件，调用方需要能处理对应格式。
- 播放地址由酷狗服务返回，可能有时效；请在需要播放时重新获取。

---

## `/song/url/new` - 获取歌曲播放地址（新版）

新版歌曲播放地址获取接口。该接口一次返回歌曲当前支持的多种音质地址；部分音频内容经过加密，客户端可能无法直接解码。调用前应先注册设备并保存返回的 `dfid` Cookie。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash
- `album_audio_id` - 专辑音频ID（可选）
- `free_part` - 是否返回试听部分
- `token`、`userid`、`vip_token`、`vip_type` - 可随登录 Cookie 一并传入；可访问的音质由账号权限决定

**请求示例：**
```bash
curl -c cookies.txt "http://localhost:3000/register/dev?platform=kugou"
# 后续请求继续使用保存的 Cookie（尤其是 dfid）
curl -b cookies.txt -c cookies.txt \
  "http://localhost:3000/song/url/new?hash=XXXXX&platform=kugou"
```

**注意事项：**
- 返回的播放地址可能是加密音频，使用前确认客户端支持对应格式
- 需要账号权限的音质应携带有效登录 Cookie

---

## 授权播放地址

授权播放适用于需要用户授权信息的歌曲。首次调用前先请求 `/register/dev`，并在客户端保存其 `Set-Cookie` 响应（包含 `dfid`）；后续请求都要带回同一组 Cookie。登录后可先调用 `/user/verify` 获取并保存 `auth` Cookie。不要把 `token`、`auth` 等凭证公开或写入客户端日志。

### `/song/auth` - 获取歌曲播放授权

获取指定歌曲的 `auth` 与 `open_time`，供 `/song/url/auth` 使用。请求需带已注册的 `dfid` Cookie；登录账号的 `auth` 可从 Cookie 读取，也可通过同名参数传入。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲 hash
- `album_audio_id` - 专辑音频 ID（可选）
- `auth` - 授权凭证（可选；也可使用 Cookie 中的 `auth`）

**请求示例：**
```bash
curl -b cookies.txt -c cookies.txt \
  "http://localhost:3000/song/auth?hash=XXXXX&platform=kugou"
```

成功响应中的 `data.auth` 和 `data.open_time` 可用于后续的授权 URL 请求。

### `/song/url/auth` - 使用授权信息获取播放地址

获取歌曲 URL，需要 `hash`、`auth` 与 `open_time`。通常先请求 `/song/auth`，再把返回的授权字段传入此接口；请求需继续携带 `dfid` Cookie。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲 hash
- `auth` - `/song/auth` 返回的授权信息
- `open_time` - `/song/auth` 返回的授权时间
- `album_id`、`album_audio_id` - 专辑 ID、专辑音频 ID（可选）
- `quality` - 音质，支持普通音质及上文列出的魔法音乐类型

**请求示例：**
```bash
curl -b cookies.txt -c cookies.txt \
  "http://localhost:3000/song/url/auth?hash=XXXXX&auth=AUTH值&open_time=时间值&quality=320&platform=kugou"
```

### `/song/url/auth/merge` - 聚合获取授权和播放地址

聚合 `/song/auth` 与 `/song/url/auth`，一次请求即可获取播放地址，无需手动传递 `open_time`。请求需要已保存的 `dfid` Cookie；如账号的 `auth` 尚未写入 Cookie，可先调用 `/user/verify`，或将 `auth` 参数传入。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲 hash
- `auth` - 授权凭证（可选；默认读取 Cookie）
- `album_id`、`album_audio_id` - 专辑 ID、专辑音频 ID（可选）
- `quality` - 音质（可选）

**请求示例：**
```bash
curl -b cookies.txt -c cookies.txt \
  "http://localhost:3000/song/url/auth/merge?hash=XXXXX&quality=320&platform=kugou"
```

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

