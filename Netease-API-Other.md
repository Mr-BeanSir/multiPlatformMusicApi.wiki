# 网易云音乐 API - 其他功能

包含排行榜、MV、视频、电台、推荐、登录、云盘、云贝、音乐人、VIP等扩展功能。

## 📚 目录

- [排行榜](#排行榜)
- [MV](#mv)
- [视频](#视频)
- [电台](#电台)
- [推荐](#推荐)
- [登录](#登录)
- [云盘](#云盘)
- [云贝](#云贝)
- [音乐人](#音乐人)
- [VIP](#vip)
- [其他功能](#其他功能)

---

## 排行榜

### `/toplist` - 所有榜单

**请求示例：**
```bash
curl "http://localhost:3000/toplist?platform=netease"
```

### `/toplist/detail` - 榜单详情

**请求示例：**
```bash
curl "http://localhost:3000/toplist/detail?platform=netease"
```

### `/top/song` - 新歌榜

**请求参数：**
- `type` - 0(全部)/7(华语)/96(欧美)/8(日本)/16(韩国)

**请求示例：**
```bash
curl "http://localhost:3000/top/song?type=0&platform=netease"
```

### `/top/list` - 排行榜

**请求参数：**
- `id` - 榜单ID

**请求示例：**
```bash
curl "http://localhost:3000/top/list?id=19723756&platform=netease"
```

---

## MV

### `/mv/detail` - MV详情

**请求参数：**
- `mvid` - MV ID

**请求示例：**
```bash
curl "http://localhost:3000/mv/detail?mvid=5436712&platform=netease"
```

### `/mv/url` - MV播放地址

**请求参数：**
- `id` - MV ID
- `r` - 分辨率，默认1080(240/480/720/1080)

**请求示例：**
```bash
curl "http://localhost:3000/mv/url?id=5436712&r=1080&platform=netease"
```

### `/mv/all` - 全部MV

**请求参数：**
- `area` - 地区(ALL/内地/港台/欧美/日本/韩国)
- `type` - 类型(全部/官方版/原生/现场版/网易出品)
- `order` - 排序(上升最快/最热/最新)
- `limit` - 返回数量，默认30
- `offset` - 偏移量

**请求示例：**
```bash
curl "http://localhost:3000/mv/all?area=内地&type=官方版&order=最热&platform=netease"
```

### `/mv/first` - 最新MV

**请求参数：**
- `area` - 地区
- `limit` - 返回数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/mv/first?platform=netease"
```

### `/mv/sub` - 收藏/取消收藏MV

需要登录。

**请求参数：**
- `mvid` - MV ID
- `t` - 1为收藏，其他为取消

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/mv/sub?mvid=5436712&t=1&platform=netease"
```

### `/mv/sublist` - 收藏的MV列表

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/mv/sublist?platform=netease"
```

---

## 视频

### `/video/detail` - 视频详情

**请求参数：**
- `id` - 视频ID

**请求示例：**
```bash
curl "http://localhost:3000/video/detail?id=89ADDE33C0AAE8EC14B99F6750DB954D&platform=netease"
```

### `/video/url` - 视频播放地址

**请求参数：**
- `id` - 视频ID

**请求示例：**
```bash
curl "http://localhost:3000/video/url?id=89ADDE33C0AAE8EC14B99F6750DB954D&platform=netease"
```

### `/video/sub` - 收藏/取消收藏视频

需要登录。

**请求参数：**
- `id` - 视频ID
- `t` - 1为收藏，其他为取消

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/video/sub?id=xxx&t=1&platform=netease"
```

---

## 电台

### `/dj/banner` - 电台banner

**请求示例：**
```bash
curl "http://localhost:3000/dj/banner?platform=netease"
```

### `/dj/catelist` - 电台分类

**请求示例：**
```bash
curl "http://localhost:3000/dj/catelist?platform=netease"
```

### `/dj/recommend` - 电台推荐

**请求示例：**
```bash
curl "http://localhost:3000/dj/recommend?platform=netease"
```

### `/dj/detail` - 电台详情

**请求参数：**
- `rid` - 电台ID

**请求示例：**
```bash
curl "http://localhost:3000/dj/detail?rid=336355127&platform=netease"
```

### `/dj/program` - 电台节目

**请求参数：**
- `rid` - 电台ID
- `limit` - 返回数量，默认30
- `offset` - 偏移量
- `asc` - 排序，true为升序

**请求示例：**
```bash
curl "http://localhost:3000/dj/program?rid=336355127&platform=netease"
```

### `/dj/sub` - 订阅/取消订阅电台

需要登录。

**请求参数：**
- `rid` - 电台ID
- `t` - 1为订阅，0为取消

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/dj/sub?rid=336355127&t=1&platform=netease"
```

### `/dj/sublist` - 订阅的电台列表

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/dj/sublist?platform=netease"
```

---

## 推荐

### `/recommend/songs` - 每日推荐歌曲

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/recommend/songs?platform=netease"
```

### `/recommend/resource` - 每日推荐歌单

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/recommend/resource?platform=netease"
```

### `/personal/fm` - 私人FM

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/personal/fm?platform=netease"
```

### `/personalized` - 推荐歌单

**请求参数：**
- `limit` - 返回数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/personalized?limit=10&platform=netease"
```

### `/personalized/newsong` - 推荐新歌

**请求参数：**
- `limit` - 返回数量，默认10

**请求示例：**
```bash
curl "http://localhost:3000/personalized/newsong?platform=netease"
```

### `/personalized/mv` - 推荐MV

**请求示例：**
```bash
curl "http://localhost:3000/personalized/mv?platform=netease"
```

---

## 登录

### `/login/cellphone` - 手机号登录

**请求参数：**
- `phone` - 手机号
- `password` - 密码（或md5_password）
- `captcha` - 验证码
- `countrycode` - 国家码，默认86

**请求示例：**
```bash
curl -X POST "http://localhost:3000/login/cellphone?phone=13800138000&password=yourpassword&platform=netease"
```

### `/login/qr/key` - 生成二维码key

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/key?platform=netease"
```

### `/login/qr/create` - 生成二维码

**请求参数：**
- `key` - 二维码key
- `qrimg` - 是否返回二维码图片base64

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/create?key=xxx&qrimg=true&platform=netease"
```

### `/login/qr/check` - 检查二维码状态

**请求参数：**
- `key` - 二维码key

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/check?key=xxx&platform=netease"
```

**返回码说明：**
- 800 - 二维码过期
- 801 - 等待扫码
- 802 - 待确认
- 803 - 登录成功

### `/login/refresh` - 刷新登录

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/login/refresh?platform=netease"
```

### `/login/status` - 登录状态

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/login/status?platform=netease"
```

### `/logout` - 退出登录

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/logout?platform=netease"
```

---

## 云盘

### `/cloud` - 云盘数据

需要登录。

**请求参数：**
- `limit` - 返回数量，默认30
- `offset` - 偏移量

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/cloud?platform=netease"
```

### `/cloud/import` - 云盘导入

需要登录。

### `/cloud/match` - 云盘匹配

需要登录。

### `/user/cloud/del` - 删除云盘歌曲

需要登录。

**请求参数：**
- `id` - 歌曲ID，多个用逗号隔开

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/user/cloud/del?id=123456&platform=netease"
```

---

## 云贝

### `/yunbei` - 云贝账户信息

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/yunbei?platform=netease"
```

### `/yunbei/sign` - 云贝签到

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/yunbei/sign?platform=netease"
```

### `/yunbei/tasks` - 云贝任务

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/yunbei/tasks?platform=netease"
```

---

## 音乐人

### `/musician/sign` - 音乐人签到

需要登录（音乐人账号）。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/musician/sign?platform=netease"
```

### `/musician/data/overview` - 音乐人数据概况

需要登录（音乐人账号）。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/musician/data/overview?platform=netease"
```

---

## VIP

### `/vip/info` - VIP信息

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/vip/info?platform=netease"
```

### `/vip/tasks` - VIP任务

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/vip/tasks?platform=netease"
```

---

## 其他功能

### `/banner` - 首页banner

**请求参数：**
- `type` - 0(PC)/1(Android)/2(iPhone)/3(iPad)

**请求示例：**
```bash
curl "http://localhost:3000/banner?type=2&platform=netease"
```

### `/captcha/sent` - 发送验证码

**请求参数：**
- `phone` - 手机号
- `ctcode` - 国家码，默认86

**请求示例：**
```bash
curl "http://localhost:3000/captcha/sent?phone=13800138000&platform=netease"
```

### `/daily/signin` - 每日签到

需要登录。

**请求示例：**
```bash
curl -H "Cookie: MUSIC_U=xxx" \
  "http://localhost:3000/daily/signin?platform=netease"
```

---

## 🔗 相关文档

- [网易云音乐 API 概览](Netease-API-Overview)
- [核心功能](Netease-API-Search) - 搜索、歌曲、专辑、歌手、歌单
- [用户相关](Netease-API-User) - 用户信息和操作
- [认证说明](Authentication) - 登录和认证方法

## 📝 完整接口列表

网易云音乐共支持362+个接口，以上列出了常用接口。完整接口列表请参考：
- [项目源码 - netease/module 目录](https://github.com/tlyanyu/multiPlatformMusicApi/tree/main/platforms/netease/module)
- [网易云音乐API概览](Netease-API-Overview)

