# QQ音乐 API 文档

QQ音乐平台支持 69+ 个 API 接口，涵盖搜索、歌曲、专辑、歌手、歌单、评论、MV 等功能。

## 基本说明

所有接口都需要添加 `platform=qqmusic` 参数。

```
http://localhost:3000/{接口}?{参数}&platform=qqmusic
```

## 🔍 搜索

### 搜索

`/search`

**说明：** 搜索歌曲、专辑、歌手、歌单、MV

**必选参数：**
- `keywords` : 关键词

**可选参数：**
- `limit` : 返回数量，默认为 30（建议不要超过30）
- `offset` : 偏移数量，用于分页
- `type`: 搜索类型；默认为 1 即单曲
  - `1`: 单曲
  - `10`: 专辑
  - `100`: 歌手
  - `1000`: 歌单
  - `1004`: MV

**接口示例：**
```
/search?keywords=周杰伦&platform=qqmusic
/search?keywords=周杰伦&type=100&platform=qqmusic
```

### 云搜索

`/cloudsearch`

**说明：** 与搜索接口类似

**参数：** 与 `/search` 相同

### 默认搜索关键词

`/search/default`

**说明：** 获取默认搜索关键词

**接口示例：**
```
/search/default?platform=qqmusic
```

### 热搜列表（详细）

`/search/hot/detail`

**说明：** 获取热搜列表详细信息

**接口示例：**
```
/search/hot/detail?platform=qqmusic
```

### 搜索建议

`/search/suggest`

**说明：** 搜索建议

**必选参数：**
- `keywords` : 关键词

**接口示例：**
```
/search/suggest?keywords=周杰伦&platform=qqmusic
```

## 🎵 歌曲

### 歌曲详情

`/song/detail`

**说明：** 获取歌曲详情

**必选参数：**
- `ids` : 音乐 id，支持多个 id，用 `,` 隔开

**接口示例：**
```
/song/detail?ids=003OUlho2HcRHC&platform=qqmusic
/song/detail?ids=003OUlho2HcRHC,004Z8Ihr0JIu5s&platform=qqmusic
```

### 歌曲 URL

`/song/url` 或 `/song/url/v1`

**说明：** 获取歌曲播放地址

**必选参数：**
- `id` : 音乐 id（支持 songmid）

**可选参数：**
- `mediaId` : 媒体 ID
- `songmid` : 歌曲 mid

**接口示例：**
```
/song/url?id=003OUlho2HcRHC&platform=qqmusic
/song/url/v1?id=003OUlho2HcRHC&platform=qqmusic
```

### 歌词

`/lyric`

**说明：** 获取歌词

**必选参数：**
- `id` : 音乐 id（songmid）

**接口示例：**
```
/lyric?id=003OUlho2HcRHC&platform=qqmusic
```

### 新版歌词

`/lyric/new`

**说明：** 获取新版歌词

**必选参数：**
- `id` : 音乐 id

**接口示例：**
```
/lyric/new?id=003OUlho2HcRHC&platform=qqmusic
```

### 歌曲副歌部分

`/song/chorus`

**说明：** 获取歌曲副歌部分（高潮时间点）

**必选参数：**
- `id` : 音乐 id

**接口示例：**
```
/song/chorus?id=003OUlho2HcRHC&platform=qqmusic
```

### 歌曲动态封面

`/song/dynamic/cover`

**说明：** 获取歌曲动态封面

**必选参数：**
- `id` : 音乐 id

**接口示例：**
```
/song/dynamic/cover?id=003OUlho2HcRHC&platform=qqmusic
```

### 喜欢音乐

`/like`

**说明：** 喜欢歌曲（需要登录）

**必选参数：**
- `id` : 歌曲 id
- `like` : 布尔值，默认 true 即喜欢，若为 false 则取消喜欢

**接口示例：**
```
/like?id=003OUlho2HcRHC&platform=qqmusic
/like?id=003OUlho2HcRHC&like=false&platform=qqmusic
```

### 喜欢音乐列表

`/likelist`

**说明：** 获取喜欢的音乐列表（需要登录）

**接口示例：**
```
/likelist?platform=qqmusic
```

## 📀 专辑

### 专辑详情

`/album`

**说明：** 获取专辑内容

**必选参数：**
- `id` : 专辑 id（或 albummid）

**接口示例：**
```
/album?id=002fRO0N4FftzY&platform=qqmusic
```

### 新碟上架

`/album/new`

**说明：** 获取新碟

**可选参数：**
- `area` : 地区，默认为 1
  - `1`: 内地
  - `2`: 港台
  - `3`: 欧美
  - `4`: 韩国
  - `5`: 日本
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/album/new?area=1&platform=qqmusic
```

### 收藏/取消收藏专辑

`/album/sub`

**说明：** 收藏/取消收藏专辑（需要登录）

**必选参数：**
- `id` : 专辑 id
- `t` : 1 为收藏，0 为取消收藏

**接口示例：**
```
/album/sub?id=002fRO0N4FftzY&t=1&platform=qqmusic
```

### 已收藏专辑列表

`/album/sublist`

**说明：** 获取已收藏专辑列表（需要登录）

**可选参数：**
- `limit` : 返回数量，默认为 25
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/album/sublist?platform=qqmusic
```

## 🎤 歌手

### 歌手详情

`/artist/detail`

**说明：** 获取歌手详情

**必选参数：**
- `id` : 歌手 id（singermid）

**接口示例：**
```
/artist/detail?id=003Nz2So3XXYek&platform=qqmusic
```

### 歌手专辑

`/artist/album`

**说明：** 获取歌手专辑列表

**必选参数：**
- `id` : 歌手 id（singermid）

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/album?id=003Nz2So3XXYek&platform=qqmusic
```

### 歌手歌曲

`/artist/songs`

**说明：** 获取歌手歌曲

**必选参数：**
- `id` : 歌手 id（singermid）

**可选参数：**
- `limit` : 返回数量，默认为 100
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/songs?id=003Nz2So3XXYek&platform=qqmusic
```

### 歌手 MV

`/artist/mv`

**说明：** 获取歌手 MV

**必选参数：**
- `id` : 歌手 id（singermid）

**可选参数：**
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/mv?id=003Nz2So3XXYek&platform=qqmusic
```

### 歌手分类列表

`/artist/list`

**说明：** 获取歌手分类列表

**可选参数：**
- `area` : 地区，-100=全部，200=内地，2=港台，5=欧美，4=日本，3=韩国，6=其他
- `genre` : 风格，-100=全部，1=流行，2=摇滚，3=爵士，4=电子，5=民谣，6=R&B/Soul，7=古典，8=乡村，9=蓝调
- `index` : 首字母，-100=热门
- `sex` : 性别，-100=全部，0=男，1=女，2=组合
- `sin` : 起始位置，用于分页
- `cur_page` : 当前页码

**接口示例：**
```
/artist/list?area=200&platform=qqmusic
```

### 收藏/取消收藏歌手

`/artist/sub`

**说明：** 收藏/取消收藏歌手（需要登录）

**必选参数：**
- `id` : 歌手 id
- `t` : 1 为收藏，0 为取消收藏

**接口示例：**
```
/artist/sub?id=003Nz2So3XXYek&t=1&platform=qqmusic
```

### 收藏的歌手列表

`/artist/sublist`

**说明：** 获取收藏的歌手列表（需要登录）

**可选参数：**
- `limit` : 返回数量，默认为 25
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/sublist?platform=qqmusic
```

### 热门歌手

`/top/artists`

**说明：** 获取热门歌手

**可选参数：**
- `limit` : 返回数量，默认为 50
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/top/artists?platform=qqmusic
```

## 📝 歌单

### 歌单详情

`/playlist/detail`

**说明：** 获取歌单详情

**必选参数：**
- `id` : 歌单 id（dissid）

**接口示例：**
```
/playlist/detail?id=8256741662&platform=qqmusic
```

### 歌单所有歌曲

`/playlist/track/all`

**说明：** 获取歌单所有歌曲

**必选参数：**
- `id` : 歌单 id

**可选参数：**
- `limit` : 返回数量，默认为全部
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/playlist/track/all?id=8256741662&platform=qqmusic
```

### 歌单分类

`/playlist/catlist`

**说明：** 获取歌单分类

**接口示例：**
```
/playlist/catlist?platform=qqmusic
```

### 精品歌单标签

`/playlist/highquality/tags`

**说明：** 获取精品歌单标签

**接口示例：**
```
/playlist/highquality/tags?platform=qqmusic
```

### 歌单广场

`/top/playlist`

**说明：** 获取歌单广场

**可选参数：**
- `cat` : 分类 ID
- `limit` : 返回数量，默认为 50
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/top/playlist?platform=qqmusic
```

### 新建歌单

`/playlist/create`

**说明：** 新建歌单（需要登录）

**必选参数：**
- `name` : 歌单名

**接口示例：**
```
/playlist/create?name=测试歌单&platform=qqmusic
```

### 删除歌单

`/playlist/delete`

**说明：** 删除歌单（需要登录）

**必选参数：**
- `id` : 歌单 id

**接口示例：**
```
/playlist/delete?id=8256741662&platform=qqmusic
```

### 更新歌单

`/playlist/update`

**说明：** 更新歌单信息（需要登录）

**必选参数：**
- `id` : 歌单 id

**可选参数：**
- `name` : 歌单名
- `desc` : 歌单描述
- `tags` : 歌单标签

**接口示例：**
```
/playlist/update?id=8256741662&name=新名字&platform=qqmusic
```

### 添加/删除歌曲到歌单

`/playlist/tracks`

**说明：** 添加或删除歌曲到歌单（需要登录）

**必选参数：**
- `op` : add=添加，del=删除
- `pid` : 歌单 id
- `tracks` : 歌曲 mid，可多个，用逗号隔开

**接口示例：**
```
/playlist/tracks?op=add&pid=8256741662&tracks=003OUlho2HcRHC&platform=qqmusic
/playlist/tracks?op=del&pid=8256741662&tracks=003OUlho2HcRHC&platform=qqmusic
```

### 收藏/取消收藏歌单

`/playlist/subscribe`

**说明：** 收藏/取消收藏歌单（需要登录）

**必选参数：**
- `id` : 歌单 id
- `t` : 1 为收藏，2 为取消收藏

**接口示例：**
```
/playlist/subscribe?id=8256741662&t=1&platform=qqmusic
```

## 📊 排行榜

### 所有榜单

`/toplist`

**说明：** 获取所有榜单

**接口示例：**
```
/toplist?platform=qqmusic
```

### 榜单详情

`/toplist/detail/v2`

**说明：** 获取榜单详情

**必选参数：**
- `id` : 榜单 id（topid）

**接口示例：**
```
/toplist/detail/v2?id=62&platform=qqmusic
```

### 榜单歌曲

`/toplist/songs` 或 `/toplist/songs/v2`

**说明：** 获取榜单歌曲

**必选参数：**
- `id` : 榜单 id

**可选参数：**
- `limit` : 返回数量，默认为 100
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/toplist/songs?id=62&platform=qqmusic
```

### 新歌榜

`/top/song`

**说明：** 获取新歌榜

**可选参数：**
- `type` : 地区类型，0=内地，1=港台，2=欧美，3=韩国，4=日本

**接口示例：**
```
/top/song?type=0&platform=qqmusic
```

## 🎬 MV

### MV 详情

`/mv/detail`

**说明：** 获取 MV 详情

**必选参数：**
- `id` : MV id（vid）

**接口示例：**
```
/mv/detail?id=o0041odi47p&platform=qqmusic
```

### MV 详细信息

`/mv/detail/info`

**说明：** 获取 MV 详细信息

**必选参数：**
- `id` : MV id

**接口示例：**
```
/mv/detail/info?id=o0041odi47p&platform=qqmusic
```

### MV 播放地址

`/mv/url`

**说明：** 获取 MV 播放地址

**必选参数：**
- `id` : MV id

**可选参数：**
- `r` : 分辨率，可选 fhd, hd, sd, ld

**接口示例：**
```
/mv/url?id=o0041odi47p&platform=qqmusic
```

### 全部 MV

`/mv/all`

**说明：** 获取全部 MV

**可选参数：**
- `area` : 地区，内地，港台，欧美，韩国，日本
- `version` : 版本，全部，影视，现场，舞蹈
- `type` : 类型，全部，流行，摇滚，民谣，电子，R&B/Soul，爵士，乡村，古典，说唱
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/mv/all?area=内地&platform=qqmusic
```

### 热门 MV

`/mv/hot`

**说明：** 获取热门 MV

**可选参数：**
- `limit` : 返回数量，默认为 20

**接口示例：**
```
/mv/hot?platform=qqmusic
```

### 最新 MV

`/mv/new`

**说明：** 获取最新 MV

**可选参数：**
- `area` : 地区
- `limit` : 返回数量，默认为 20

**接口示例：**
```
/mv/new?platform=qqmusic
```

### MV 排行榜

`/mv/rank`

**说明：** 获取 MV 排行榜

**可选参数：**
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/mv/rank?platform=qqmusic
```

### MV 焦点图

`/mv/focus`

**说明：** 获取 MV 焦点图

**接口示例：**
```
/mv/focus?platform=qqmusic
```

### 收藏 MV

`/mv/subscribe`

**说明：** 收藏 MV（需要登录）

**必选参数：**
- `id` : MV id

**接口示例：**
```
/mv/subscribe?id=o0041odi47p&platform=qqmusic
```

### 收藏的 MV 列表

`/mv/sublist`

**说明：** 获取收藏的 MV 列表（需要登录）

**可选参数：**
- `limit` : 返回数量，默认为 25
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/mv/sublist?platform=qqmusic
```

### MV 收藏列表

`/mv/collection`

**说明：** 获取 MV 收藏列表（需要登录）

**可选参数：**
- `limit` : 返回数量
- `offset` : 偏移数量

**接口示例：**
```
/mv/collection?platform=qqmusic
```

### MV 列表

`/mv/list`

**说明：** 获取 MV 列表

**可选参数：**
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/mv/list?platform=qqmusic
```

## 💬 评论

### 热门评论

`/comment/hot`

**说明：** 获取热门评论

**必选参数：**
- `id` : 资源 id
- `type` : 资源类型（歌曲, MV, 专辑等）

**可选参数：**
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/comment/hot?id=003OUlho2HcRHC&type=song&platform=qqmusic
```

### 最新评论

`/comment/new`

**说明：** 获取最新评论

**必选参数：**
- `id` : 资源 id
- `type` : 资源类型

**可选参数：** 同热门评论

**接口示例：**
```
/comment/new?id=003OUlho2HcRHC&type=song&platform=qqmusic
```

## 👤 用户

### 用户详情

`/user/detail`

**说明：** 获取用户详情

**可选参数：**
- `id` : 用户 id（需要登录）

**接口示例：**
```
/user/detail?platform=qqmusic
```

### 用户歌单

`/user/playlist`

**说明：** 获取用户歌单（需要登录）

**可选参数：**
- `limit` : 返回数量，默认为 50
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/user/playlist?platform=qqmusic
```

### 用户创建的歌单

`/user/playlist/created`

**说明：** 获取用户创建的歌单（需要登录）

**接口示例：**
```
/user/playlist/created?platform=qqmusic
```

### 用户收藏的歌单

`/user/playlist/liked`

**说明：** 获取用户收藏的歌单（需要登录）

**接口示例：**
```
/user/playlist/liked?platform=qqmusic
```

### 用户收藏统计

`/user/subcount`

**说明：** 获取用户收藏统计（需要登录）

**接口示例：**
```
/user/subcount?platform=qqmusic
```

## 🔐 登录

### 二维码登录

详见 [认证说明](Authentication#qq音乐认证) 文档。

**1. 获取二维码 key**

```
/login/qr/key?platform=qqmusic
```

**2. 轮询检查登录状态**

```
/login/qr/check?key=YOUR_KEY&platform=qqmusic
```

### 刷新登录

`/login/refresh`

**说明：** 刷新登录状态（需要登录）

**接口示例：**
```
/login/refresh?platform=qqmusic
```

## 🎲 推荐

### 每日推荐歌曲

`/recommend/songs`

**说明：** 获取每日推荐歌曲（需要登录）

**接口示例：**
```
/recommend/songs?platform=qqmusic
```

### 私人 FM

`/personal/fm`

**说明：** 获取私人 FM

**接口示例：**
```
/personal/fm?platform=qqmusic
```

### 推荐歌单

`/personalized`

**说明：** 获取推荐歌单

**可选参数：**
- `limit` : 返回数量，默认为 30

**接口示例：**
```
/personalized?limit=10&platform=qqmusic
```

### 智能播放

`/playmode/intelligence/list`

**说明：** 获取智能播放列表

**必选参数：**
- `id` : 歌曲 id
- `pid` : 歌单 id

**接口示例：**
```
/playmode/intelligence/list?id=003OUlho2HcRHC&pid=8256741662&platform=qqmusic
```

## ❤️ 喜欢/收藏

### 垃圾桶

`/fm/trash`

**说明：** 将歌曲加入垃圾桶（需要登录）

**必选参数：**
- `id` : 歌曲 id

**接口示例：**
```
/fm/trash?id=003OUlho2HcRHC&platform=qqmusic
```

### 订阅的电台

`/dj/sublist`

**说明：** 获取订阅的电台列表（需要登录）

**接口示例：**
```
/dj/sublist?platform=qqmusic
```

## 完整接口列表

QQ音乐平台共支持 69+ 个接口。完整接口列表请参考：

- [项目源码 - qqmusic/module 目录](https://github.com/tlyanyu/multiPlatformMusicApi/tree/main/platforms/qqmusic/module)

## 注意事项

### 1. 搜索限制

QQ音乐搜索接口的 `limit` 参数建议不要超过 30，否则可能返回空结果。

### 2. ID 格式

QQ音乐使用多种 ID 格式：
- `songid` - 数字格式的歌曲 ID
- `songmid` - 字符串格式的歌曲 mid（更常用）
- `albummid` - 专辑 mid
- `singermid` - 歌手 mid
- `dissid` - 歌单 ID

### 3. 认证要求

部分接口需要登录认证，需要提供：
- `uin` - 用户 ID
- `qm_keyst` - 登录凭证

详见 [认证说明](Authentication#qq音乐认证) 文档。

## 相关文档

- [快速开始](Quick-Start)
- [认证说明](Authentication)
- [API 概览](API-Overview)
- [网易云音乐 API](Netease-API)
- [酷狗音乐 API](KuGou-API)

