# QQ音乐 API - MV相关

MV相关接口，包含MV详情、播放地址、分类、排行榜、收藏等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/mv/detail` | 获取MV详情 | ❌ |
| `/mv/detail/info` | 获取MV详细信息 | ❌ |
| `/mv/url` | 获取MV播放地址 | ❌* |
| `/mv/all` | 全部MV | ❌ |
| `/mv/hot` | 热门MV | ❌ |
| `/mv/new` | 最新MV | ❌ |
| `/mv/rank` | MV排行榜 | ❌ |
| `/mv/focus` | MV焦点图 | ❌ |
| `/mv/list` | MV分类列表 | ❌ |
| `/mv/subscribe` | 收藏/取消收藏MV | ✅ |
| `/mv/sublist` | 收藏的MV列表 | ✅ |
| `/mv/collection` | MV合集 | ❌ |

> \* 高清MV可能需要VIP会员

---

## `/mv/detail` - 获取MV详情

获取MV的详细信息，包括基本信息和所有可用分辨率。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `mvid` - MV的vid
- `uin` - QQ音乐用户uin（可选）
- `qm_keyst` - QQ音乐认证信息（可选）

**请求示例：**
```bash
curl "http://localhost:3000/mv/detail?mvid=m00414ghlaa&platform=qqmusic"
```

**返回数据包含：**
- `id` - MV的vid
- `name` - MV名称
- `desc` - MV描述
- `artistId` - 主要歌手ID
- `artistName` - 主要歌手名称
- `artists` - 所有歌手列表
- `cover` - 封面图片
- `duration` - 时长（毫秒）
- `playCount` - 播放次数
- `publishTime` - 发布时间
- `brs` - 可用分辨率列表

---

## `/mv/detail/info` - 获取MV详细信息

获取MV的播放统计信息。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `mvid` - MV的vid

**请求示例：**
```bash
curl "http://localhost:3000/mv/detail/info?mvid=m00414ghlaa&platform=qqmusic"
```

**返回数据包含：**
- `playCount` - 播放次数
- `commentCount` - 评论数
- `isfav` - 是否收藏

---

## `/mv/url` - 获取MV播放地址

获取MV的播放URL。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - MV的vid
- `r` - 分辨率，可选值：
  - `144` - 试看
  - `240` - 标清
  - `480` - 高清
  - `720` - 超清
  - `1080` - 蓝光（默认）
- `uin` - QQ音乐用户uin（高清需要）
- `qm_keyst` - QQ音乐认证信息（高清需要）

**请求示例：**
```bash
# 获取标清播放地址
curl "http://localhost:3000/mv/url?id=m00414ghlaa&r=240&platform=qqmusic"

# 获取蓝光播放地址（需要VIP）
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/mv/url?id=m00414ghlaa&r=1080&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

**返回数据包含：**
- `url` - 播放地址
- `r` - 分辨率
- `size` - 文件大小
- `brs` - 所有可用分辨率列表

---

## `/mv/all` - 全部MV

获取全部MV列表，功能与 `/mv/new` 相同。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0
- `style` - 样式类型，默认1
- `tag` - 标签分类，默认0

**请求示例：**
```bash
curl "http://localhost:3000/mv/all?platform=qqmusic"
```

---

## `/mv/hot` - 热门MV

获取热门MV列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0
- `style` - 样式类型，默认1
- `tag` - 标签分类，可选值：
  - `16` - 内地（默认）
  - `17` - 港台
  - `18` - 欧美
  - `19` - 韩国
  - `20` - 日本

**请求示例：**
```bash
# 获取内地热门MV
curl "http://localhost:3000/mv/hot?platform=qqmusic"

# 获取欧美热门MV
curl "http://localhost:3000/mv/hot?tag=18&platform=qqmusic"
```

**返回数据包含：**
- `mvs` - MV列表
- `total` - 总数量

---

## `/mv/new` - 最新MV

获取最新MV列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0
- `style` - 样式类型，默认1
- `tag` - 标签分类，默认0

**请求示例：**
```bash
curl "http://localhost:3000/mv/new?limit=30&platform=qqmusic"
```

**返回数据包含：**
- `mvs` - MV列表
- `total` - 总数量

---

## `/mv/rank` - MV排行榜

获取不同地区的MV排行榜。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `area` - 地区类型，可选值：
  - `0` - 总榜（默认）
  - `1` - 内地
  - `2` - 港台
  - `3` - 欧美
  - `4` - 韩国
  - `5` - 日本

**请求示例：**
```bash
# 总榜
curl "http://localhost:3000/mv/rank?platform=qqmusic"

# 内地榜
curl "http://localhost:3000/mv/rank?area=1&platform=qqmusic"

# 欧美榜
curl "http://localhost:3000/mv/rank?area=3&platform=qqmusic"
```

**返回数据包含：**
- `mvs` - MV列表
  - 包含 `rank`（排名）、`trend`（趋势）、`isNew`（是否新上榜）等排行榜特有字段
- `hasMore` - 固定为false（排行榜数据固定数量）

---

## `/mv/focus` - MV焦点图

获取焦点推荐的MV列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/mv/focus?platform=qqmusic"
```

**返回数据包含：**
- `mvs` - MV列表
- `hasMore` - 固定为false

---

## `/mv/list` - MV分类列表

按地区、类型、排序筛选获取MV列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `limit` - 返回数量，默认20
- `offset` - 偏移量，默认0
- `area` - 地区ID，可选值：
  - `15` - 全部（默认）
  - `16` - 内地
  - `17` - 港台
  - `18` - 欧美
  - `19` - 韩国
  - `20` - 日本
- `type` - 类型ID，可选值：
  - `7` - 全部（默认）
  - `8` - MV
  - `9` - 现场
  - `10` - 翻唱
  - `11` - 舞蹈
  - `12` - 影视
  - `13` - 综艺
  - `14` - 儿歌
- `order` - 排序方式，可选值：
  - `0` - 最热（默认）
  - `1` - 最新

**请求示例：**
```bash
# 获取全部MV
curl "http://localhost:3000/mv/list?platform=qqmusic"

# 获取内地现场MV，按最新排序
curl "http://localhost:3000/mv/list?area=16&type=9&order=1&platform=qqmusic"
```

**返回数据包含：**
- `mvs` - MV列表
- `total` - 总数量

---

## `/mv/subscribe` - 收藏/取消收藏MV

收藏或取消收藏MV，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - MV的vid
- `t` - 操作类型
  - `1` - 收藏
  - `0` - 取消收藏
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
# 收藏MV
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/mv/subscribe?id=m00414ghlaa&t=1&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"

# 取消收藏MV
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/mv/subscribe?id=m00414ghlaa&t=0&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

## `/mv/sublist` - 收藏的MV列表

获取用户收藏的MV列表，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息
- `limit` - 返回数量，默认12
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/mv/sublist?uin=你的uin&qm_keyst=你的keyst&limit=20&platform=qqmusic"
```

**返回数据包含：**
- `data` - MV列表
- `more` - 是否有更多数据
- `total` - 总数量

---

## `/mv/collection` - MV合集

获取精选的MV合集列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/mv/collection?platform=qqmusic"
```

**返回数据包含：**
- `mvs` - MV合集列表
  - `id` - 合集ID
  - `title` - 合集标题
  - `subtitle` - 合集副标题
  - `cover` - 合集封面

---

## 🔗 相关文档

- [QQ音乐 API 概览](QQMusic-API-Overview)
- [QQ音乐 API - 搜索相关](QQMusic-API-Search)
- [QQ音乐 API - 歌曲相关](QQMusic-API-Song)
- [QQ音乐 API - 歌手相关](QQMusic-API-Artist)
- [认证说明](Authentication)

