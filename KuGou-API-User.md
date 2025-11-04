# 酷狗音乐 API - 用户相关

用户相关接口，包含用户详情、歌单、关注、历史记录、VIP等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/user/detail` | 获取用户详情 | ✅ |
| `/user/playlist` | 获取用户歌单 | ✅ |
| `/user/follow` | 获取用户关注列表 | ✅ |
| `/user/history` | 获取播放历史 | ✅ |
| `/user/listen` | 获取收听记录 | ✅ |
| `/user/vip/detail` | 获取VIP详情 | ✅ |
| `/user/cloud` | 用户云盘 | ✅ |
| `/user/cloud/url` | 云盘歌曲地址 | ✅ |
| `/user/video/collect` | 用户收藏的视频 | ✅ |
| `/user/video/love` | 用户喜欢的视频 | ✅ |

---

## `/user/detail` - 获取用户详情

获取用户的基本信息，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/detail?userid=123456&token=xxx&platform=kugou"
```

**返回数据包含：**
- 用户名
- 头像
- 性别
- 等级
- VIP状态
- 粉丝数
- 关注数

---

## `/user/playlist` - 获取用户歌单

获取用户创建和收藏的歌单，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/playlist?userid=123456&token=xxx&platform=kugou"
```

---

## `/user/follow` - 获取用户关注列表

获取用户关注的歌手和用户，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/follow?userid=123456&token=xxx&platform=kugou"
```

---

## `/user/history` - 获取播放历史

获取用户的播放历史记录，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/history?userid=123456&token=xxx&platform=kugou"
```

---

## `/user/listen` - 获取收听记录

获取用户的详细收听记录，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/listen?userid=123456&token=xxx&platform=kugou"
```

---

## `/user/vip/detail` - 获取VIP详情

获取用户的VIP详细信息，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/vip/detail?userid=123456&token=xxx&platform=kugou"
```

**返回数据包含：**
- VIP类型
- VIP等级
- 到期时间
- VIP权益

---

## `/user/cloud` - 用户云盘

获取用户云盘中的歌曲列表，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/cloud?userid=123456&token=xxx&platform=kugou"
```

---

## `/user/cloud/url` - 云盘歌曲地址

获取云盘歌曲的播放地址，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 歌曲hash
- `userid` - 用户ID
- `token` - 用户token

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/cloud/url?hash=XXXXX&userid=123456&token=xxx&platform=kugou"
```

---

## `/user/video/collect` - 用户收藏的视频

获取用户收藏的视频列表，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/video/collect?userid=123456&token=xxx&platform=kugou"
```

---

## `/user/video/love` - 用户喜欢的视频

获取用户喜欢的视频列表，需要登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID
- `token` - 用户token
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认20

**请求示例：**
```bash
curl -H "Cookie: token=xxx; userid=123456" \
  "http://localhost:3000/user/video/love?userid=123456&token=xxx&platform=kugou"
```

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 登录相关](KuGou-API-Login)
- [酷狗音乐 API - 歌单相关](KuGou-API-Playlist)
- [认证说明](Authentication)

