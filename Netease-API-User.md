# 网易云音乐 API - 用户相关

用户相关接口，包含用户信息、歌单、关注、播放记录等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/user/detail` | 用户详情 | ❌ |
| `/user/account` | 账号信息 | ✅ |
| `/user/playlist` | 用户歌单 | ❌ |
| `/user/record` | 用户播放记录 | ❌ |
| `/user/follows` | 用户关注列表 | ❌ |
| `/user/followeds` | 用户粉丝列表 | ❌ |
| `/user/subcount` | 用户信息统计 | ✅ |
| `/user/level` | 用户等级 | ✅ |
| `/user/update` | 更新用户信息 | ✅ |
| `/follow` | 关注/取关用户 | ✅ |

---

## `/user/detail` - 用户详情

**请求参数：**
- `platform` - 固定值 `netease`
- `uid` - 用户ID

**请求示例：**
```bash
curl "http://localhost:3000/user/detail?uid=32953014&platform=netease"
```

---

## `/user/account` - 账号信息

需要登录，获取当前登录用户的账号信息。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/user/account?platform=netease"
```

---

## `/user/playlist` - 用户歌单

**请求参数：**
- `platform` - 固定值 `netease`
- `uid` - 用户ID
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/user/playlist?uid=32953014&platform=netease"
```

---

## `/user/record` - 用户播放记录

**请求参数：**
- `platform` - 固定值 `netease`
- `uid` - 用户ID
- `type` - 1为周，0为全部，默认0

**请求示例：**
```bash
# 获取周播放记录
curl "http://localhost:3000/user/record?uid=32953014&type=1&platform=netease"

# 获取全部播放记录
curl "http://localhost:3000/user/record?uid=32953014&type=0&platform=netease"
```

---

## `/user/follows` - 用户关注列表

**请求参数：**
- `platform` - 固定值 `netease`
- `uid` - 用户ID
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/user/follows?uid=32953014&platform=netease"
```

---

## `/user/followeds` - 用户粉丝列表

**请求参数：**
- `platform` - 固定值 `netease`
- `uid` - 用户ID
- `limit` - 返回数量，默认30
- `offset` - 偏移量，默认0

**请求示例：**
```bash
curl "http://localhost:3000/user/followeds?uid=32953014&platform=netease"
```

---

## `/user/subcount` - 用户信息统计

需要登录，获取用户的歌单、收藏、MV、DJ数量。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/user/subcount?platform=netease"
```

---

## `/user/level` - 用户等级

需要登录，获取用户等级信息。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/user/level?platform=netease"
```

---

## `/user/update` - 更新用户信息

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `gender` - 性别，0/1/2
- `birthday` - 生日时间戳
- `nickname` - 昵称
- `province` - 省份码
- `city` - 城市码
- `signature` - 签名

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/user/update?nickname=新昵称&platform=netease"
```

---

## `/follow` - 关注/取关用户

需要登录。

**请求参数：**
- `platform` - 固定值 `netease`
- `id` - 用户ID
- `t` - 1为关注，其他为取关

**请求示例：**
```bash
# 关注用户
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/follow?id=32953014&t=1&platform=netease"

# 取关用户
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/follow?id=32953014&t=0&platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [搜索相关](Netease-API-Search) | [歌曲相关](Netease-API-Song) | [歌单相关](Netease-API-Playlist) | [评论相关](Netease-API-Comment)
- [认证说明](Authentication) - 登录和认证方法

