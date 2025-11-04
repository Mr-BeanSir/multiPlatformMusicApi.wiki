# QQ音乐 API - 用户、登录、推荐等

用户相关、登录、推荐、排行榜、评论等综合功能接口。

## 📑 接口列表

### 用户相关

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/user/detail` | 获取用户详情 | ✅ |
| `/user/playlist` | 获取用户歌单（全部） | ✅ |
| `/user/playlist/created` | 获取用户创建的歌单 | ✅ |
| `/user/playlist/liked` | 获取用户收藏的歌单 | ✅ |
| `/user/subcount` | 获取用户收藏计数 | ✅ |

### 登录相关

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/login/qr/key` | 获取登录二维码 | ❌ |
| `/login/qr/check` | 检查二维码登录状态 | ❌ |
| `/login/refresh` | 刷新登录状态 | ✅ |

### 推荐相关

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/recommend/songs` | 每日推荐歌曲 | ✅ |
| `/personal/fm` | 私人FM | ✅ |
| `/personalized` | 推荐歌单 | ❌ |

### 排行榜相关

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/toplist` | 获取所有排行榜 | ❌ |
| `/toplist/detail/v2` | 排行榜详情V2 | ❌ |
| `/toplist/songs` | 排行榜歌曲 | ❌ |
| `/toplist/songs/v2` | 排行榜歌曲V2 | ❌ |
| `/top/song` | 新歌速递 | ❌ |

### 评论相关

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/comment/hot` | 热门评论 | ❌ |
| `/comment/new` | 最新评论 | ❌ |

### 其他功能

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/like` | 喜欢音乐 | ✅ |
| `/likelist` | 喜欢列表 | ✅ |
| `/fm/trash` | 垃圾桶 | ✅ |
| `/playmode/intelligence/list` | 智能播放列表 | ✅ |
| `/dj/sublist` | 订阅的电台 | ✅ |

---

## 用户相关接口

### `/user/detail` - 获取用户详情

获取用户的基本信息。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/user/detail?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

### `/user/playlist` - 获取用户歌单（全部）

获取用户创建和收藏的所有歌单。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/user/playlist?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

### `/user/playlist/created` - 获取用户创建的歌单

获取用户自己创建的歌单。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/user/playlist/created?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

### `/user/playlist/liked` - 获取用户收藏的歌单

获取用户收藏的歌单。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/user/playlist/liked?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

### `/user/subcount` - 获取用户收藏计数

**注意：** QQ音乐平台不支持此功能。

**请求示例：**
```bash
curl "http://localhost:3000/user/subcount?platform=qqmusic"
```

---

## 登录相关接口

### `/login/qr/key` - 获取登录二维码

获取二维码用于扫码登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/key?platform=qqmusic"
```

**返回数据包含：**
- `unikey` - 二维码唯一标识（用于检查登录状态）
- `qrImg` - 二维码图片（Base64格式）

---

### `/login/qr/check` - 检查二维码登录状态

检查二维码扫描和登录状态。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `key` - 二维码唯一标识（从 `/login/qr/key` 获取）

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/check?key=xxx&platform=qqmusic"
```

**返回状态码：**
- `801` - 等待扫码
- `802` - 已扫码，等待确认
- `803` - 登录成功（返回cookie信息）
- `800` - 二维码已过期
- `500` - 登录失败

**成功登录后返回：**
- `cookie` - 登录凭证（包含 `uin`、`qm_keyst` 等）
- `expireTime` - 过期时间

---

### `/login/refresh` - 刷新登录状态

刷新登录凭证，延长有效期。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- 其他认证参数（根据需要）

**请求示例：**
```bash
curl "http://localhost:3000/login/refresh?platform=qqmusic&..."
```

---

## 推荐相关接口

### `/recommend/songs` - 每日推荐歌曲

获取每日推荐的30首歌曲。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/recommend/songs?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

### `/personal/fm` - 私人FM

获取个性化推荐的私人FM歌曲（猜你喜欢）。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/personal/fm?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

**返回数据：**
每次返回3首推荐歌曲，包含推荐理由。

---

### `/personalized` - 推荐歌单

获取个性化推荐歌单。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/personalized?platform=qqmusic"
```

---

## 排行榜相关接口

### `/toplist` - 获取所有排行榜

获取所有排行榜列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/toplist?platform=qqmusic"
```

**返回数据包含：**
- `toplists` - 排行榜列表
  - `id` - 排行榜ID
  - `name` - 排行榜名称
  - `coverUrl` - 封面图片
  - `playCount` - 播放次数
  - `songList` - 歌曲预览（前3首）

---

### `/toplist/detail/v2` - 排行榜详情V2

获取排行榜的详细信息和歌曲列表（新版）。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 排行榜ID

**请求示例：**
```bash
curl "http://localhost:3000/toplist/detail/v2?id=4&platform=qqmusic"
```

---

### `/toplist/songs` - 排行榜歌曲

获取排行榜歌曲列表（旧版）。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `topId` - 排行榜ID
- `limit` - 返回数量，默认100
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/toplist/songs?topId=4&platform=qqmusic"
```

---

### `/toplist/songs/v2` - 排行榜歌曲V2

获取排行榜歌曲列表（新版）。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `topId` - 排行榜ID
- `limit` - 返回数量，默认100
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/toplist/songs/v2?topId=4&platform=qqmusic"
```

---

### `/top/song` - 新歌速递

获取最新发布的歌曲。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `type` - 地区类型，可选值：
  - `1` - 内地
  - `2` - 欧美
  - `3` - 日本
  - `4` - 韩国
  - `5` - 最新（默认）
  - `6` - 港台

**请求示例：**
```bash
# 获取最新歌曲
curl "http://localhost:3000/top/song?platform=qqmusic"

# 获取内地新歌
curl "http://localhost:3000/top/song?type=1&platform=qqmusic"
```

---

## 评论相关接口

### `/comment/hot` - 热门评论

获取资源的热门评论。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 资源ID
- `type` - 资源类型，可选值：
  - `0` 或 `song` - 歌曲（默认）
  - `1` 或 `mv` - MV
  - `2` 或 `playlist` - 歌单
  - `3` 或 `album` - 专辑
  - `4` 或 `dj` - 电台
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0

**请求示例：**
```bash
# 获取歌曲热门评论
curl "http://localhost:3000/comment/hot?id=102065756&type=0&platform=qqmusic"

# 获取歌单热门评论
curl "http://localhost:3000/comment/hot?id=8213783486&type=2&platform=qqmusic"
```

---

### `/comment/new` - 最新评论

获取资源的最新评论。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 资源ID
- `type` - 资源类型（同 `/comment/hot`）
- `sortType` - 排序方式
  - `2` - 最热
  - `3` - 最新（默认）
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0
- `cursor` - 游标（用于分页）

**请求示例：**
```bash
curl "http://localhost:3000/comment/new?id=102065756&type=0&platform=qqmusic"
```

---

## 其他功能接口

### `/like` - 喜欢音乐

喜欢或取消喜欢歌曲（添加到"我喜欢"歌单）。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌曲ID
- `like` - 操作类型
  - `true` - 喜欢
  - `false` - 取消喜欢
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
# 喜欢歌曲
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/like?id=102065756&like=true&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"

# 取消喜欢
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/like?id=102065756&like=false&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

### `/likelist` - 喜欢列表

获取用户喜欢的歌单ID列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/likelist?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

### `/fm/trash` - 垃圾桶

**注意：** QQ音乐平台不支持此功能。

**请求示例：**
```bash
curl "http://localhost:3000/fm/trash?platform=qqmusic"
```

**返回：**
```json
{
  "code": 200,
  "count": 0,
  "songs": []
}
```

---

### `/playmode/intelligence/list` - 智能播放列表

获取智能推荐的歌曲列表（心动模式）。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playmode/intelligence/list?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

**返回数据：**
返回149首智能推荐歌曲。

---

### `/dj/sublist` - 订阅的电台

**注意：** QQ音乐平台不支持此功能。

**请求示例：**
```bash
curl "http://localhost:3000/dj/sublist?platform=qqmusic"
```

**返回：**
```json
{
  "code": 200,
  "message": "该平台不支持该功能"
}
```

---

## 🔗 相关文档

- [QQ音乐 API 概览](QQMusic-API-Overview)
- [QQ音乐 API - 搜索相关](QQMusic-API-Search)
- [QQ音乐 API - 歌曲相关](QQMusic-API-Song)
- [QQ音乐 API - 歌单相关](QQMusic-API-Playlist)
- [认证说明](Authentication)

