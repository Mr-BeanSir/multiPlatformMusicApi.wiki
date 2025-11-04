# QQ音乐 API - 专辑相关

专辑相关接口，包含专辑详情、新碟上架、收藏等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/album` | 获取专辑详情 | ❌ |
| `/album/new` | 新碟上架 | ❌ |
| `/album/sub` | 收藏/取消收藏专辑 | ✅ |
| `/album/sublist` | 已收藏专辑列表 | ✅ |

---

## `/album` - 获取专辑详情

获取专辑的详细信息，包括专辑信息和所有歌曲列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 专辑ID

**请求示例：**
```bash
curl "http://localhost:3000/album?id=1193959&platform=qqmusic"
```

**返回数据包含：**
- `album` - 专辑信息
  - `id` - 专辑ID
  - `mid` - 专辑MID
  - `name` - 专辑名称
  - `coverImgUrl` - 专辑封面
  - `trackCount` - 歌曲数量
  - `createTime` - 发布时间
  - `description` - 专辑描述
  - `artist` - 歌手信息
- `songs` - 歌曲列表

---

## `/album/new` - 新碟上架

获取新碟上架列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `area` - 地区，可选值：
  - `1` - 内地（默认）
  - `2` - 港台
  - `3` - 欧美
  - `4` - 韩国
  - `5` - 日本
- `start` - 起始位置，默认0
- `num` - 每页数量，默认20

**请求示例：**
```bash
# 获取内地新碟
curl "http://localhost:3000/album/new?platform=qqmusic"

# 获取港台新碟
curl "http://localhost:3000/album/new?area=2&num=30&platform=qqmusic"

# 获取欧美新碟
curl "http://localhost:3000/album/new?area=3&platform=qqmusic"
```

**返回数据包含：**
- `albums` - 专辑列表
  - `id` - 专辑ID
  - `mid` - 专辑MID
  - `name` - 专辑名称
  - `artist` - 歌手名称
  - `picUrl` - 封面图片URL
  - `size` - 歌曲数量
  - `publishTime` - 发布时间
  - `company` - 发行公司
- `total` - 总数量

---

## `/album/sub` - 收藏/取消收藏专辑

收藏或取消收藏专辑，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 专辑ID
- `t` - 操作类型
  - `1` - 收藏
  - `0` - 取消收藏
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
# 收藏专辑
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/album/sub?id=1193959&t=1&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"

# 取消收藏专辑
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/album/sub?id=1193959&t=0&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

## `/album/sublist` - 已收藏专辑列表

获取用户已收藏的专辑列表，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息
- `limit` - 返回数量，默认25
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/album/sublist?uin=你的uin&qm_keyst=你的keyst&limit=20&platform=qqmusic"
```

**返回数据包含：**
- `data` - 专辑列表
  - `id` - 专辑ID
  - `mid` - 专辑MID
  - `name` - 专辑名称
  - `coverImgUrl` - 封面图片URL
  - `trackCount` - 歌曲数量
  - `createTime` - 发布时间
- `more` - 是否有更多数据
- `total` - 总数量

---

## 🔗 相关文档

- [QQ音乐 API 概览](QQMusic-API-Overview)
- [QQ音乐 API - 搜索相关](QQMusic-API-Search)
- [QQ音乐 API - 歌曲相关](QQMusic-API-Song)
- [QQ音乐 API - 歌手相关](QQMusic-API-Artist)
- [认证说明](Authentication)

