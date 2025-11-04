# 网易云音乐 API - 歌单相关

歌单相关接口，包含歌单详情、创建、编辑、收藏等完整功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/playlist/detail` | 歌单详情 | ❌ |
| `/playlist/track/all` | 歌单所有歌曲 | ❌ |
| `/playlist/catlist` | 歌单分类 | ❌ |
| `/playlist/hot` | 热门歌单分类 | ❌ |
| `/top/playlist` | 歌单广场 | ❌ |
| `/top/playlist/highquality` | 精品歌单 | ❌ |
| `/playlist/create` | 新建歌单 | ✅ |
| `/playlist/delete` | 删除歌单 | ✅ |
| `/playlist/name/update` | 更新歌单名 | ✅ |
| `/playlist/desc/update` | 更新歌单描述 | ✅ |
| `/playlist/cover/update` | 更新歌单封面 | ✅ |
| `/playlist/tracks` | 添加/删除歌曲 | ✅ |
| `/playlist/subscribe` | 收藏/取消收藏歌单 | ✅ |

---

## `/playlist/detail` - 歌单详情

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌单ID
- `s` - 歌单最近的s个收藏者，默认8

**请求示例：**
```bash
curl "http://localhost:3000/playlist/detail?id=24381616&platform=netease"
```

---

## `/playlist/track/all` - 歌单所有歌曲

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌单ID
- `limit` - 返回数量
- `offset` - 偏移量

**请求示例：**
```bash
curl "http://localhost:3000/playlist/track/all?id=24381616&platform=netease"
```

---

## `/playlist/catlist` - 歌单分类

**请求示例：**
```bash
curl "http://localhost:3000/playlist/catlist?platform=netease"
```

---

## `/top/playlist` - 歌单广场

**请求参数：**
- `platform` - 固定值 `netease`
- `cat` - 分类，如"华语"、"流行"等
- `order` - new/hot，默认hot
- `limit` - 返回数量，默认50
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/top/playlist?cat=华语&platform=netease"
```

---

## `/top/playlist/highquality` - 精品歌单

**请求参数：**
- `platform` - 固定值 `netease`
- `cat` - 分类
- `limit` - 返回数量，默认50
- `before` - 分页参数，取上一页最后一个歌单的updateTime

**请求示例：**
```bash
curl "http://localhost:3000/top/playlist/highquality?cat=华语&platform=netease"
```

---

## `/playlist/create` - 新建歌单

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `name` - 歌单名
- `privacy` - 是否隐私，10为隐私

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/playlist/create?name=我的歌单&platform=netease"
```

---

## `/playlist/delete` - 删除歌单

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌单ID

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/playlist/delete?id=123456&platform=netease"
```

---

## `/playlist/name/update` - 更新歌单名

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌单ID
- `name` - 新歌单名

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/playlist/name/update?id=123456&name=新名字&platform=netease"
```

---

## `/playlist/desc/update` - 更新歌单描述

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌单ID
- `desc` - 歌单描述

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/playlist/desc/update?id=123456&desc=描述&platform=netease"
```

---

## `/playlist/tracks` - 添加/删除歌曲

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `op` - add(添加)/del(删除)
- `pid` - 歌单ID
- `tracks` - 歌曲ID，多个用逗号隔开

**请求示例：**
```bash
# 添加歌曲
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/playlist/tracks?op=add&pid=123456&tracks=347230&platform=netease"

# 删除歌曲
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/playlist/tracks?op=del&pid=123456&tracks=347230&platform=netease"
```

---

## `/playlist/subscribe` - 收藏/取消收藏歌单

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 歌单ID
- `t` - 1为收藏，2为取消收藏

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/playlist/subscribe?id=24381616&t=1&platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [搜索相关](Netease-API-Search) | [歌曲相关](Netease-API-Song) | [专辑相关](Netease-API-Album) | [歌手相关](Netease-API-Artist)

