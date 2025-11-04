# QQ音乐 API - 歌手相关

歌手相关接口，包含歌手详情、专辑、歌曲、MV、分类列表、收藏等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/artist/detail` | 获取歌手详情 | ❌ |
| `/artist/album` | 获取歌手专辑列表 | ❌ |
| `/artist/songs` | 获取歌手歌曲列表 | ❌ |
| `/artist/mv` | 获取歌手MV列表 | ❌ |
| `/artist/list` | 歌手分类列表 | ❌ |
| `/artist/sub` | 收藏/取消收藏歌手 | ✅ |
| `/artist/sublist` | 已收藏的歌手列表 | ✅ |
| `/top/artists` | 热门歌手TOP10 | ❌ |

---

## `/artist/detail` - 获取歌手详情

获取歌手的详细信息。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌手MID（注意：使用歌手MID，不是ID）

**请求示例：**
```bash
curl "http://localhost:3000/artist/detail?id=003Nz2So3XXYek&platform=qqmusic"
```

**返回数据包含：**
- `id` - 歌手MID
- `name` - 歌手名称
- `picUrl` - 歌手头像
- `description` - 歌手简介

---

## `/artist/album` - 获取歌手专辑列表

获取歌手的所有专辑。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌手MID
- `limit` - 返回数量，默认50
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/artist/album?id=003Nz2So3XXYek&limit=20&platform=qqmusic"
```

**返回数据包含：**
- `hotAlbums` - 专辑列表
  - `id` - 专辑ID
  - `mid` - 专辑MID
  - `name` - 专辑名称
  - `coverImgUrl` - 封面图片
  - `trackCount` - 歌曲数量
  - `createTime` - 发布时间
- `more` - 是否有更多数据
- `total` - 总数量

---

## `/artist/songs` - 获取歌手歌曲列表

获取歌手的所有歌曲。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌手MID
- `limit` - 返回数量，默认100
- `offset` - 偏移量，默认0
- `order` - 排序方式
  - `hot` - 按热度排序（默认）
  - `time` - 按时间排序

**请求示例：**
```bash
# 获取热门歌曲
curl "http://localhost:3000/artist/songs?id=003Nz2So3XXYek&platform=qqmusic"

# 获取最新歌曲
curl "http://localhost:3000/artist/songs?id=003Nz2So3XXYek&order=time&platform=qqmusic"
```

**返回数据包含：**
- `songs` - 歌曲列表
- `more` - 是否有更多数据
- `total` - 总数量

---

## `/artist/mv` - 获取歌手MV列表

获取歌手的所有MV。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌手MID
- `limit` - 返回数量，默认50
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/artist/mv?id=003Nz2So3XXYek&platform=qqmusic"
```

**返回数据包含：**
- `mvs` - MV列表
  - `id` - MV的vid
  - `name` - MV名称
  - `coverImgUrl` - 封面图片
  - `playCount` - 播放次数
- `hasMore` - 是否有更多数据
- `total` - 总数量

---

## `/artist/list` - 歌手分类列表

按分类筛选获取歌手列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `type` - 性别分类
  - `-100` - 全部（默认）
  - `0` - 男
  - `1` - 女
  - `2` - 组合
- `area` - 地区分类
  - `-100` - 全部（默认）
  - `200` - 内地
  - `2` - 港台
  - `5` - 欧美
  - `4` - 日本
  - `3` - 韩国
  - `6` - 其他
- `initial` - 首字母
  - `-100` - 热门（默认）
  - `1-26` - A-Z
  - `27` - #
- `genre` - 流派（QQ音乐特有）
  - `-100` - 全部（默认）
  - `1` - 流行
  - `2` - 摇滚
  - `3` - 民谣
  - 等...
- `limit` - 返回数量，默认80，最大100
- `offset` - 偏移量，默认0

**请求示例：**
```bash
# 获取全部歌手
curl "http://localhost:3000/artist/list?platform=qqmusic"

# 获取内地男歌手
curl "http://localhost:3000/artist/list?type=0&area=200&platform=qqmusic"

# 获取欧美流行歌手
curl "http://localhost:3000/artist/list?area=5&genre=1&platform=qqmusic"
```

**返回数据包含：**
- `artists` - 歌手列表
- `more` - 是否有更多数据
- `total` - 总数量

---

## `/artist/sub` - 收藏/取消收藏歌手

收藏或取消收藏歌手，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌手MID
- `t` - 操作类型
  - `1` - 收藏
  - `0` - 取消收藏
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
# 收藏歌手
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/artist/sub?id=003Nz2So3XXYek&t=1&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"

# 取消收藏歌手
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/artist/sub?id=003Nz2So3XXYek&t=0&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

## `/artist/sublist` - 已收藏的歌手列表

获取用户已收藏的歌手列表，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/artist/sublist?uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

**返回数据包含：**
- `data` - 歌手列表
  - `id` - 歌手MID
  - `name` - 歌手名称
  - `picUrl` - 歌手头像

---

## `/top/artists` - 热门歌手TOP10

获取热门歌手TOP10，无需参数。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/top/artists?platform=qqmusic"
```

**返回数据包含：**
- `artists` - 歌手列表（固定返回前10位）
  - `id` - 歌手MID
  - `name` - 歌手名称
  - `picUrl` - 歌手头像
- `hasMore` - 固定为false

---

## 🔗 相关文档

- [QQ音乐 API 概览](QQMusic-API-Overview)
- [QQ音乐 API - 搜索相关](QQMusic-API-Search)
- [QQ音乐 API - 歌曲相关](QQMusic-API-Song)
- [QQ音乐 API - 专辑相关](QQMusic-API-Album)
- [QQ音乐 API - MV相关](QQMusic-API-MV)
- [认证说明](Authentication)

