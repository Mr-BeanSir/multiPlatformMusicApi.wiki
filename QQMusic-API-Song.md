# QQ音乐 API - 歌曲相关

歌曲相关接口，包含歌曲详情、播放地址、歌词等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/song/detail` | 获取歌曲详情 | ❌ |
| `/song/url` | 获取歌曲播放地址 | ❌* |
| `/song/url/v1` | 获取歌曲播放地址V1 | ❌* |
| `/lyric` | 获取歌词（旧版） | ❌ |
| `/lyric/new` | 获取歌词（新版） | ❌ |
| `/song/chorus` | 副歌部分 | ❌ |
| `/song/dynamic/cover` | 动态封面 | ❌ |

> \* VIP歌曲需要登录并提供 `uin` 和 `qm_keyst` 参数

---

## `/song/detail` - 获取歌曲详情

获取单个或多个歌曲的详细信息。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌曲ID（单个）
- `ids` - 歌曲ID列表（多个，逗号分隔）

**请求示例：**
```bash
# 单个歌曲
curl "http://localhost:3000/song/detail?id=102065756&platform=qqmusic"

# 多个歌曲
curl "http://localhost:3000/song/detail?ids=102065756,4830342&platform=qqmusic"
```

**返回数据包含：**
- `id` - 歌曲ID
- `mid` - 歌曲MID（重要：用于获取播放地址）
- `name` - 歌曲名称
- `ar` - 歌手列表
- `al` - 专辑信息
- `dt` - 歌曲时长（毫秒）
- `mv` - MV的vid
- `fee` - 付费类型
- `alia` - 别名

---

## `/song/url` - 获取歌曲播放地址

获取歌曲的播放URL，支持多种音质。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌曲ID，或使用 `mid`
- `mid` - 歌曲MID（推荐使用）
- `level` - 音质等级，可选值：
  - `standard` - 标准（128k）
  - `high` - 较高（192k）
  - `exhigh` - 极高（320k，默认）
  - `lossless` - 无损（flac）
  - `hires` - 高解析度（Hi-Res）
  - `dolby` - 杜比全景声
  - `sky` - 臻品母带
- `uin` - QQ音乐用户uin（VIP歌曲需要）
- `qm_keyst` - QQ音乐认证信息（VIP歌曲需要）

**请求示例：**
```bash
# 使用歌曲ID获取默认音质
curl "http://localhost:3000/song/url?id=102065756&platform=qqmusic"

# 使用MID获取无损音质
curl "http://localhost:3000/song/url?mid=003fA11C2mX5Zc&level=lossless&platform=qqmusic"

# VIP歌曲（需要登录）
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/song/url?mid=003fA11C2mX5Zc&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

**注意事项：**
- 推荐使用 `mid` 而非 `id` 获取播放地址
- VIP歌曲需要提供有效的 `uin` 和 `qm_keyst`
- 高音质（无损、Hi-Res等）需要VIP会员

---

## `/song/url/v1` - 获取歌曲播放地址V1

功能与 `/song/url` 完全相同。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` 或 `mid` - 歌曲标识
- `level` - 音质等级
- `uin` - QQ音乐用户uin（可选）
- `qm_keyst` - QQ音乐认证信息（可选）

**请求示例：**
```bash
curl "http://localhost:3000/song/url/v1?mid=003fA11C2mX5Zc&platform=qqmusic"
```

---

## `/lyric` - 获取歌词（旧版）

获取歌曲歌词，包含原文和翻译。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌曲ID

**请求示例：**
```bash
curl "http://localhost:3000/lyric?id=102065756&platform=qqmusic"
```

**返回数据包含：**
- `lrc` - 原文歌词
- `tlyric` - 翻译歌词
- `roma` - 罗马音
- `trans` - 译文标识

---

## `/lyric/new` - 获取歌词（新版）

推荐使用的歌词接口，支持 `id` 或 `mid` 参数。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌曲ID，或使用 `mid`
- `mid` - 歌曲MID

**请求示例：**
```bash
# 使用ID
curl "http://localhost:3000/lyric/new?id=102065756&platform=qqmusic"

# 使用MID
curl "http://localhost:3000/lyric/new?mid=003fA11C2mX5Zc&platform=qqmusic"
```

**返回数据格式：**
```json
{
  "lrc": {
    "version": 0,
    "lyric": "[00:00.00]歌词内容..."
  },
  "tlyric": {
    "version": 0,
    "lyric": "[00:00.00]翻译歌词..."
  },
  "klyric": null,
  "romalrc": null
}
```

---

## `/song/chorus` - 副歌部分

**注意：** QQ音乐平台不支持副歌功能。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌曲ID

**请求示例：**
```bash
curl "http://localhost:3000/song/chorus?id=102065756&platform=qqmusic"
```

**返回：**
```json
{
  "code": 200,
  "message": "该平台不支持副歌功能"
}
```

---

## `/song/dynamic/cover` - 动态封面

**注意：** QQ音乐平台不支持动态封面功能。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌曲ID

**请求示例：**
```bash
curl "http://localhost:3000/song/dynamic/cover?id=102065756&platform=qqmusic"
```

**返回：**
```json
{
  "code": 200,
  "message": "该平台不支持动态封面"
}
```

---

## 🔗 相关文档

- [QQ音乐 API 概览](QQMusic-API-Overview)
- [QQ音乐 API - 搜索相关](QQMusic-API-Search)
- [QQ音乐 API - 专辑相关](QQMusic-API-Album)
- [QQ音乐 API - 歌手相关](QQMusic-API-Artist)
- [QQ音乐 API - 歌单相关](QQMusic-API-Playlist)

