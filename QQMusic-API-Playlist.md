# QQ音乐 API - 歌单相关

歌单相关接口，包含歌单详情、分类、创建、编辑、收藏等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/playlist/detail` | 获取歌单详情 | ❌ |
| `/playlist/track/all` | 获取歌单所有歌曲 | ❌ |
| `/playlist/catlist` | 歌单分类列表 | ❌ |
| `/playlist/highquality/tags` | 精品歌单标签 | ❌ |
| `/top/playlist` | 歌单广场 | ❌ |
| `/playlist/create` | 新建歌单 | ✅ |
| `/playlist/delete` | 删除歌单 | ✅ |
| `/playlist/update` | 更新歌单信息 | ✅ |
| `/playlist/tracks` | 添加/删除歌曲 | ✅ |
| `/playlist/subscribe` | 收藏/取消收藏歌单 | ✅ |

---

## `/playlist/detail` - 获取歌单详情

获取歌单的详细信息，包括歌单信息和歌曲列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌单ID
- `limit` - 返回歌曲数量，默认10000
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/playlist/detail?id=8213783486&platform=qqmusic"
```

**返回数据包含：**
- `playlist` - 歌单信息
  - `id` - 歌单ID
  - `name` - 歌单名称
  - `description` - 歌单描述
  - `coverImgUrl` - 封面图片
  - `playCount` - 播放次数
  - `subCount` - 收藏次数
  - `trackCount` - 歌曲数量
  - `creator` - 创建者信息
  - `createTime` - 创建时间
  - `tags` - 标签列表
  - `tracks` - 歌曲列表

**注意：** ID小于等于1000时，会被视为排行榜ID，调用排行榜接口。

---

## `/playlist/track/all` - 获取歌单所有歌曲

获取歌单的所有歌曲列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌单ID
- `limit` - 返回数量，默认10000
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/playlist/track/all?id=8213783486&platform=qqmusic"
```

**返回数据包含：**
- `songs` - 歌曲列表

---

## `/playlist/catlist` - 歌单分类列表

获取所有歌单分类。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/playlist/catlist?platform=qqmusic"
```

**返回数据包含：**
- `all` - 全部分类
- `sub` - 子分类列表
- `categories` - 分类映射（key为group_id，value为分类名称）

**分类说明：**
- 热门
- 语种（国语、英语、粤语、韩语、日语等）
- 流派（流行、摇滚、民谣、R&B、嘻哈等）
- 主题（ACG、经典、影视、古风等）
- 心情（伤感、快乐、治愈、励志等）
- 场景（睡前、学习、运动、开车等）

---

## `/playlist/highquality/tags` - 精品歌单标签

**注意：** QQ音乐平台不支持此功能。

**请求参数：**
- `platform` - 固定值 `qqmusic`

**请求示例：**
```bash
curl "http://localhost:3000/playlist/highquality/tags?platform=qqmusic"
```

**返回：**
```json
{
  "code": 200,
  "message": "该平台不支持功能"
}
```

---

## `/top/playlist` - 歌单广场

获取分类歌单列表。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `cat` - 分类名称（参考 `/playlist/catlist` 获取的分类）
- `limit` - 返回数量，默认50
- `offset` - 偏移量，默认0

**请求示例：**
```bash
# 获取流行歌单
curl "http://localhost:3000/top/playlist?cat=流行&platform=qqmusic"

# 获取华语歌单
curl "http://localhost:3000/top/playlist?cat=国语&limit=30&platform=qqmusic"
```

**返回数据包含：**
- `playlists` - 歌单列表
- `total` - 总数量
- `hasMore` - 是否有更多数据

---

## `/playlist/create` - 新建歌单

创建新歌单，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `name` - 歌单名称
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playlist/create?name=我的歌单&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

**返回数据包含：**
- `id` - 歌单ID
- `playlist` - 歌单信息
  - `id` - 歌单ID
  - `dirId` - 目录ID
  - `name` - 歌单名称

---

## `/playlist/delete` - 删除歌单

删除用户创建的歌单，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌单ID
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playlist/delete?id=123456&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

## `/playlist/update` - 更新歌单信息

更新歌单的名称、描述、标签等信息，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌单ID
- `name` - 歌单名称（可选）
- `desc` - 歌单描述（可选）
- `tags` - 标签，多个用分号分隔（可选）
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playlist/update?id=123456&name=新名称&desc=新描述&tags=流行;华语&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

**注意：** 描述更新可能不生效。

---

## `/playlist/tracks` - 添加/删除歌曲

向歌单添加或删除歌曲，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `op` - 操作类型
  - `add` - 添加歌曲
  - `del` - 删除歌曲
- `pid` - 歌单ID
- `tracks` - 歌曲ID列表，多个用逗号分隔
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
# 添加歌曲
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playlist/tracks?op=add&pid=123456&tracks=102065756,4830342&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"

# 删除歌曲
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playlist/tracks?op=del&pid=123456&tracks=102065756&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

## `/playlist/subscribe` - 收藏/取消收藏歌单

收藏或取消收藏歌单，需要登录。

**请求参数：**
- `platform` - 固定值 `qqmusic`
- `id` - 歌单ID（支持多个，用逗号分隔）
- `t` - 操作类型
  - `1` - 收藏
  - `0` - 取消收藏
- `uin` - QQ音乐用户uin
- `qm_keyst` - QQ音乐认证信息

**请求示例：**
```bash
# 收藏歌单
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playlist/subscribe?id=8213783486&t=1&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"

# 取消收藏歌单
curl -H "Cookie: uin=你的uin; qm_keyst=你的keyst" \
  "http://localhost:3000/playlist/subscribe?id=8213783486&t=0&uin=你的uin&qm_keyst=你的keyst&platform=qqmusic"
```

---

## 🔗 相关文档

- [QQ音乐 API 概览](QQMusic-API-Overview)
- [QQ音乐 API - 搜索相关](QQMusic-API-Search)
- [QQ音乐 API - 歌曲相关](QQMusic-API-Song)
- [QQ音乐 API - 用户相关](QQMusic-API-User)
- [认证说明](Authentication)

