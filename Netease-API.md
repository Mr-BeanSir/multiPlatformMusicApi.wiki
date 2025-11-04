# 网易云音乐 API 文档

网易云音乐平台支持 362+ 个 API 接口，涵盖搜索、歌曲、专辑、歌手、歌单、评论、用户、电台等功能。

## 基本说明

所有接口都需要添加 `platform=netease` 参数。

```
http://localhost:3000/{接口}?{参数}&platform=netease
```

## 🔍 搜索

### 搜索

`/search`

**说明：** 搜索歌曲、专辑、歌手、歌单、用户、MV、歌词、电台、视频

**必选参数：**
- `keywords` : 关键词

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页，如 :(页数 -1)*30, 其中 30 为 limit 的值，默认为 0
- `type`: 搜索类型；默认为 1 即单曲
  - `1`: 单曲
  - `10`: 专辑
  - `100`: 歌手
  - `1000`: 歌单
  - `1002`: 用户
  - `1004`: MV
  - `1006`: 歌词
  - `1009`: 电台
  - `1014`: 视频
  - `2000`: 声音

**接口示例：**
```
/search?keywords=海阔天空&platform=netease
/search?keywords=海阔天空&type=100&platform=netease
```

### 云搜索

`/cloudsearch`

**说明：** 与搜索接口类似，但支持更多功能

**参数：** 与 `/search` 相同

### 默认搜索关键词

`/search/default`

**说明：** 获取默认搜索关键词

**接口示例：**
```
/search/default?platform=netease
```

### 热搜列表

`/search/hot`

**说明：** 获取热门搜索列表

**接口示例：**
```
/search/hot?platform=netease
```

### 热搜列表（详细）

`/search/hot/detail`

**说明：** 获取热搜列表详细信息

**接口示例：**
```
/search/hot/detail?platform=netease
```

### 搜索建议

`/search/suggest`

**说明：** 搜索建议

**必选参数：**
- `keywords` : 关键词

**可选参数：**
- `type` : 如果传 'mobile' 则返回移动端数据

**接口示例：**
```
/search/suggest?keywords=海阔天空&platform=netease
```

### 搜索多重匹配

`/search/multimatch`

**说明：** 获取搜索多重匹配数据

**必选参数：**
- `keywords` : 关键词

**接口示例：**
```
/search/multimatch?keywords=海阔天空&platform=netease
```

## 🎵 歌曲

### 歌曲详情

`/song/detail`

**说明：** 获取歌曲详情

**必选参数：**
- `ids` : 音乐 id，支持多个 id，用 `,` 隔开

**接口示例：**
```
/song/detail?ids=347230&platform=netease
/song/detail?ids=347230,347231&platform=netease
```

### 歌曲 URL

`/song/url` 或 `/song/url/v1`

**说明：** 获取歌曲播放地址

**必选参数：**
- `id` : 音乐 id

**可选参数：**
- `br` : 码率，默认设置了 999000 即最大码率，可选：128000, 192000, 320000, 999000

**接口示例：**
```
/song/url?id=33894312&platform=netease
/song/url/v1?id=33894312&level=standard&platform=netease
```

### 歌词

`/lyric`

**说明：** 获取歌词

**必选参数：**
- `id` : 音乐 id

**接口示例：**
```
/lyric?id=33894312&platform=netease
```

### 新版歌词

`/lyric/new`

**说明：** 获取新版歌词（包含逐字歌词）

**必选参数：**
- `id` : 音乐 id

**接口示例：**
```
/lyric/new?id=1901371647&platform=netease
```

### 歌曲副歌部分

`/song/chorus`

**说明：** 获取歌曲副歌部分（高潮时间点）

**必选参数：**
- `id` : 音乐 id

**接口示例：**
```
/song/chorus?id=33894312&platform=netease
```

### 喜欢音乐

`/like`

**说明：** 喜欢歌曲

**必选参数：**
- `id` : 歌曲 id
- `like` : 布尔值，默认 true 即喜欢，若为 false 则取消喜欢

**接口示例：**
```
/like?id=347230&platform=netease
/like?id=347230&like=false&platform=netease
```

### 喜欢音乐列表

`/likelist`

**说明：** 获取喜欢的音乐列表

**必选参数：**
- `uid` : 用户 id

**接口示例：**
```
/likelist?uid=32953014&platform=netease
```

## 📀 专辑

### 专辑详情

`/album`

**说明：** 获取专辑内容

**必选参数：**
- `id` : 专辑 id

**接口示例：**
```
/album?id=32311&platform=netease
```

### 专辑详情动态

`/album/detail`

**说明：** 获取专辑详情（动态信息）

**必选参数：**
- `id` : 专辑 id

**接口示例：**
```
/album/detail?id=32311&platform=netease
```

### 所有新碟

`/album/new`

**说明：** 获取全部新碟

**可选参数：**
- `area` : 地区，ALL=全部，ZH=华语，EA=欧美，KR=韩国，JP=日本
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/album/new?area=ALL&platform=netease
```

### 最新专辑

`/album/newest`

**说明：** 获取最新专辑

**接口示例：**
```
/album/newest?platform=netease
```

### 收藏/取消收藏专辑

`/album/sub`

**说明：** 收藏/取消收藏专辑

**必选参数：**
- `id` : 专辑 id
- `t` : 1 为收藏，其他为取消收藏

**接口示例：**
```
/album/sub?id=32311&t=1&platform=netease
```

### 已收藏专辑列表

`/album/sublist`

**说明：** 获取已收藏专辑列表

**可选参数：**
- `limit` : 返回数量，默认为 25
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/album/sublist?platform=netease
```

## 🎤 歌手

### 歌手单曲

`/artists`

**说明：** 获取歌手单曲

**必选参数：**
- `id` : 歌手 id

**接口示例：**
```
/artists?id=6452&platform=netease
```

### 歌手详情

`/artist/detail`

**说明：** 获取歌手详情

**必选参数：**
- `id` : 歌手 id

**接口示例：**
```
/artist/detail?id=6452&platform=netease
```

### 歌手专辑

`/artist/album`

**说明：** 获取歌手专辑列表

**必选参数：**
- `id` : 歌手 id

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/album?id=6452&platform=netease
```

### 歌手全部歌曲

`/artist/songs`

**说明：** 获取歌手全部歌曲

**必选参数：**
- `id` : 歌手 id

**可选参数：**
- `order` : hot=热门，time=时间，默认为 hot
- `limit` : 返回数量，默认为 50
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/songs?id=6452&platform=netease
```

### 歌手 MV

`/artist/mv`

**说明：** 获取歌手 MV

**必选参数：**
- `id` : 歌手 id

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/mv?id=6452&platform=netease
```

### 歌手描述

`/artist/desc`

**说明：** 获取歌手描述

**必选参数：**
- `id` : 歌手 id

**接口示例：**
```
/artist/desc?id=6452&platform=netease
```

### 歌手分类列表

`/artist/list`

**说明：** 获取歌手分类列表

**可选参数：**
- `type` : -1=全部，1=男歌手，2=女歌手，3=乐队
- `area` : -1=全部，7=华语，96=欧美，8=日本，16=韩国，0=其他
- `initial` : 按首字母索引查找，如 a, b, c...，默认为 -1
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/list?type=1&area=7&initial=b&platform=netease
```

### 收藏/取消收藏歌手

`/artist/sub`

**说明：** 收藏/取消收藏歌手

**必选参数：**
- `id` : 歌手 id
- `t` : 1 为收藏，其他为取消收藏

**接口示例：**
```
/artist/sub?id=6452&t=1&platform=netease
```

### 收藏的歌手列表

`/artist/sublist`

**说明：** 获取收藏的歌手列表

**可选参数：**
- `limit` : 返回数量，默认为 25
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/artist/sublist?platform=netease
```

### 热门歌手

`/top/artists`

**说明：** 获取热门歌手

**可选参数：**
- `limit` : 返回数量，默认为 50
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/top/artists?platform=netease
```

## 📝 歌单

### 歌单详情

`/playlist/detail`

**说明：** 获取歌单详情

**必选参数：**
- `id` : 歌单 id

**可选参数：**
- `s` : 歌单最近的 s 个收藏者，默认为 8

**接口示例：**
```
/playlist/detail?id=24381616&platform=netease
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
/playlist/track/all?id=24381616&platform=netease
```

### 歌单分类

`/playlist/catlist`

**说明：** 获取歌单分类

**接口示例：**
```
/playlist/catlist?platform=netease
```

### 热门歌单分类

`/playlist/hot`

**说明：** 获取热门歌单分类

**接口示例：**
```
/playlist/hot?platform=netease
```

### 歌单广场

`/top/playlist`

**说明：** 获取歌单广场

**可选参数：**
- `cat` : tag，如 "华语"、"流行"、"摇滚"等
- `order` : 可选值为 'new' 和 'hot'，默认为 'hot'
- `limit` : 返回数量，默认为 50
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/top/playlist?cat=华语&platform=netease
/top/playlist?cat=华语&order=new&platform=netease
```

### 精品歌单

`/top/playlist/highquality`

**说明：** 获取精品歌单

**可选参数：**
- `cat` : tag，如 "华语"、"流行"、"摇滚"等
- `limit` : 返回数量，默认为 50
- `before` : 分页参数，取上一页最后一个歌单的 updateTime

**接口示例：**
```
/top/playlist/highquality?cat=华语&platform=netease
```

### 新建歌单

`/playlist/create`

**说明：** 新建歌单

**必选参数：**
- `name` : 歌单名

**可选参数：**
- `privacy` : 是否隐私歌单，默认否，传 '10' 则为隐私歌单

**接口示例：**
```
/playlist/create?name=测试歌单&platform=netease
```

### 删除歌单

`/playlist/delete`

**说明：** 删除歌单

**必选参数：**
- `id` : 歌单 id

**接口示例：**
```
/playlist/delete?id=2947311456&platform=netease
```

### 更新歌单信息

`/playlist/desc/update`

**说明：** 更新歌单描述

**必选参数：**
- `id` : 歌单 id
- `desc` : 歌单描述

**接口示例：**
```
/playlist/desc/update?id=24381616&desc=测试描述&platform=netease
```

### 更新歌单名

`/playlist/name/update`

**说明：** 更新歌单名

**必选参数：**
- `id` : 歌单 id
- `name` : 歌单名

**接口示例：**
```
/playlist/name/update?id=24381616&name=新名字&platform=netease
```

### 更新歌单封面

`/playlist/cover/update`

**说明：** 更新歌单封面

**必选参数：**
- `id` : 歌单 id
- `imgUrl` : 图片 url，需要先上传图片获取 url

**接口示例：**
```
/playlist/cover/update?id=24381616&imgUrl=http://xxx.jpg&platform=netease
```

### 添加/删除歌曲到歌单

`/playlist/tracks`

**说明：** 添加或删除歌曲到歌单

**必选参数：**
- `op` : 从歌单添加或删除歌曲，add=添加，del=删除
- `pid` : 歌单 id
- `tracks` : 歌曲 id，可多个，用逗号隔开

**接口示例：**
```
/playlist/tracks?op=add&pid=24381616&tracks=347230&platform=netease
/playlist/tracks?op=del&pid=24381616&tracks=347230&platform=netease
```

### 收藏/取消收藏歌单

`/playlist/subscribe`

**说明：** 收藏/取消收藏歌单

**必选参数：**
- `id` : 歌单 id
- `t` : 1 为收藏，2 为取消收藏

**接口示例：**
```
/playlist/subscribe?id=24381616&t=1&platform=netease
/playlist/subscribe?id=24381616&t=2&platform=netease
```

## 📊 排行榜

### 所有榜单

`/toplist`

**说明：** 获取所有榜单

**接口示例：**
```
/toplist?platform=netease
```

### 榜单详情

`/toplist/detail`

**说明：** 获取榜单详情

**接口示例：**
```
/toplist/detail?platform=netease
```

### 新歌榜

`/top/song`

**说明：** 获取新歌榜

**必选参数：**
- `type` : 地区类型，0=全部，7=华语，96=欧美，8=日本，16=韩国

**接口示例：**
```
/top/song?type=0&platform=netease
```

## 🎬 MV

### MV 详情

`/mv/detail`

**说明：** 获取 MV 详情

**必选参数：**
- `mvid` : MV id

**接口示例：**
```
/mv/detail?mvid=5436712&platform=netease
```

### MV 播放地址

`/mv/url`

**说明：** 获取 MV 播放地址

**必选参数：**
- `id` : MV id

**可选参数：**
- `r` : 分辨率，默认 1080，可选 240, 480, 720, 1080

**接口示例：**
```
/mv/url?id=5436712&platform=netease
```

### 全部 MV

`/mv/all`

**说明：** 获取全部 MV

**可选参数：**
- `area` : 地区，ALL=全部，内地，港台，欧美，日本，韩国
- `type` : 类型，全部，官方版，原生，现场版，网易出品
- `order` : 排序，上升最快，最热，最新
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/mv/all?area=内地&type=官方版&order=最热&platform=netease
```

### 最新 MV

`/mv/first`

**说明：** 获取最新 MV

**可选参数：**
- `area` : 地区，ALL=全部，内地，港台，欧美，日本，韩国
- `limit` : 返回数量，默认为 30

**接口示例：**
```
/mv/first?platform=netease
```

### 收藏/取消收藏 MV

`/mv/sub`

**说明：** 收藏/取消收藏 MV

**必选参数：**
- `mvid` : MV id
- `t` : 1 为收藏，其他为取消收藏

**接口示例：**
```
/mv/sub?mvid=5436712&t=1&platform=netease
```

### 收藏的 MV 列表

`/mv/sublist`

**说明：** 获取收藏的 MV 列表

**可选参数：**
- `limit` : 返回数量，默认为 25
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/mv/sublist?platform=netease
```

## 💬 评论

### 歌曲评论

`/comment/music`

**说明：** 获取歌曲评论

**必选参数：**
- `id` : 音乐 id

**可选参数：**
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页
- `before` : 分页参数，取上一页最后一项的 time 获取下一页数据

**接口示例：**
```
/comment/music?id=186016&platform=netease
```

### 专辑评论

`/comment/album`

**说明：** 获取专辑评论

**必选参数：**
- `id` : 专辑 id

**可选参数：** 同歌曲评论

**接口示例：**
```
/comment/album?id=32311&platform=netease
```

### 歌单评论

`/comment/playlist`

**说明：** 获取歌单评论

**必选参数：**
- `id` : 歌单 id

**可选参数：** 同歌曲评论

**接口示例：**
```
/comment/playlist?id=705123491&platform=netease
```

### MV 评论

`/comment/mv`

**说明：** 获取 MV 评论

**必选参数：**
- `id` : MV id

**可选参数：** 同歌曲评论

**接口示例：**
```
/comment/mv?id=5436712&platform=netease
```

### 热门评论

`/comment/hot`

**说明：** 获取热门评论

**必选参数：**
- `id` : 资源 id
- `type` : 数字，资源类型：0=歌曲，1=MV，2=歌单，3=专辑，4=电台，5=视频，6=动态

**可选参数：**
- `limit` : 返回数量，默认为 20
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/comment/hot?id=186016&type=0&platform=netease
```

### 最新评论

`/comment/new`

**说明：** 获取最新评论

**必选参数：**
- `id` : 资源 id
- `type` : 数字，资源类型（同上）

**可选参数：** 同热门评论

**接口示例：**
```
/comment/new?id=186016&type=0&platform=netease
```

### 楼层评论

`/comment/floor`

**说明：** 获取楼层评论

**必选参数：**
- `parentCommentId` : 评论 id
- `id` : 资源 id
- `type` : 数字，资源类型（同上）

**可选参数：**
- `limit` : 返回数量，默认为 20
- `time` : 分页参数

**接口示例：**
```
/comment/floor?parentCommentId=1438569889&id=29764564&type=0&platform=netease
```

### 点赞评论

`/comment/like`

**说明：** 点赞/取消点赞评论

**必选参数：**
- `id` : 资源 id
- `cid` : 评论 id
- `t` : 1 为点赞，0 为取消点赞
- `type` : 数字，资源类型（同上）

**接口示例：**
```
/comment/like?id=29764564&cid=12840183&t=1&type=0&platform=netease
```

## 👤 用户

### 用户详情

`/user/detail`

**说明：** 获取用户详情

**必选参数：**
- `uid` : 用户 id

**接口示例：**
```
/user/detail?uid=32953014&platform=netease
```

### 用户歌单

`/user/playlist`

**说明：** 获取用户歌单

**必选参数：**
- `uid` : 用户 id

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/user/playlist?uid=32953014&platform=netease
```

### 用户播放记录

`/user/record`

**说明：** 获取用户播放记录

**必选参数：**
- `uid` : 用户 id

**可选参数：**
- `type` : 1=周，0=全部，默认为 0

**接口示例：**
```
/user/record?uid=32953014&type=1&platform=netease
```

### 用户关注列表

`/user/follows`

**说明：** 获取用户关注列表

**必选参数：**
- `uid` : 用户 id

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/user/follows?uid=32953014&platform=netease
```

### 用户粉丝列表

`/user/followeds`

**说明：** 获取用户粉丝列表

**必选参数：**
- `uid` : 用户 id

**可选参数：** 同关注列表

**接口示例：**
```
/user/followeds?uid=32953014&platform=netease
```

### 获取用户信息、歌单、收藏、MV、DJ 数量

`/user/subcount`

**说明：** 获取用户信息、歌单、收藏、MV、DJ 数量

**接口示例：**
```
/user/subcount?platform=netease
```

## 🔐 登录

### 手机号登录

`/login/cellphone`

**说明：** 手机号登录

**必选参数：**
- `phone` : 手机号码
- `password` : 密码

**可选参数：**
- `captcha` : 验证码
- `countrycode` : 国家码，默认 86

**接口示例：**
```
/login/cellphone?phone=13800138000&password=yourpassword&platform=netease
```

### 二维码登录

详见 [认证说明](Authentication#网易云音乐认证) 文档。

### 刷新登录

`/login/refresh`

**说明：** 刷新登录状态

**接口示例：**
```
/login/refresh?platform=netease
```

### 登录状态

`/login/status`

**说明：** 获取登录状态

**接口示例：**
```
/login/status?platform=netease
```

### 退出登录

`/logout`

**说明：** 退出登录

**接口示例：**
```
/logout?platform=netease
```

## 📻 电台

### 电台 banner

`/dj/banner`

**说明：** 获取电台 banner

**接口示例：**
```
/dj/banner?platform=netease
```

### 电台分类

`/dj/catelist`

**说明：** 获取电台分类

**接口示例：**
```
/dj/catelist?platform=netease
```

### 电台推荐

`/dj/recommend`

**说明：** 获取电台推荐

**接口示例：**
```
/dj/recommend?platform=netease
```

### 电台详情

`/dj/detail`

**说明：** 获取电台详情

**必选参数：**
- `rid` : 电台 id

**接口示例：**
```
/dj/detail?rid=336355127&platform=netease
```

### 电台节目

`/dj/program`

**说明：** 获取电台节目

**必选参数：**
- `rid` : 电台 id

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页
- `asc` : 排序方式，asc=升序，默认为 false（降序）

**接口示例：**
```
/dj/program?rid=336355127&platform=netease
```

### 订阅/取消订阅电台

`/dj/sub`

**说明：** 订阅/取消订阅电台

**必选参数：**
- `rid` : 电台 id
- `t` : 1 为订阅，0 为取消订阅

**接口示例：**
```
/dj/sub?rid=336355127&t=1&platform=netease
```

### 订阅的电台列表

`/dj/sublist`

**说明：** 获取订阅的电台列表

**可选参数：**
- `limit` : 返回数量，默认为 30
- `offset` : 偏移数量，用于分页

**接口示例：**
```
/dj/sublist?platform=netease
```

## 🎲 推荐

### 每日推荐歌曲

`/recommend/songs`

**说明：** 获取每日推荐歌曲（需要登录）

**接口示例：**
```
/recommend/songs?platform=netease
```

### 每日推荐歌单

`/recommend/resource`

**说明：** 获取每日推荐歌单（需要登录）

**接口示例：**
```
/recommend/resource?platform=netease
```

### 私人 FM

`/personal/fm`

**说明：** 获取私人 FM（需要登录）

**接口示例：**
```
/personal/fm?platform=netease
```

### 推荐歌单

`/personalized`

**说明：** 获取推荐歌单

**可选参数：**
- `limit` : 返回数量，默认为 30

**接口示例：**
```
/personalized?limit=10&platform=netease
```

### 推荐新歌

`/personalized/newsong`

**说明：** 获取推荐新歌

**可选参数：**
- `limit` : 返回数量，默认为 10

**接口示例：**
```
/personalized/newsong?platform=netease
```

### 推荐 MV

`/personalized/mv`

**说明：** 获取推荐 MV

**接口示例：**
```
/personalized/mv?platform=netease
```

## 🏷️ 其他

### 首页 banner

`/banner`

**说明：** 获取首页 banner

**可选参数：**
- `type` : 0=PC，1=Android，2=iPhone，3=iPad

**接口示例：**
```
/banner?type=2&platform=netease
```

### 发送验证码

`/captcha/sent`

**说明：** 发送验证码

**必选参数：**
- `phone` : 手机号码

**可选参数：**
- `ctcode` : 国家码，默认 86

**接口示例：**
```
/captcha/sent?phone=13800138000&platform=netease
```

## 完整接口列表

网易云音乐平台共支持 362+ 个接口，以上仅列出常用接口。完整接口列表请参考：

- [项目源码 - netease/module 目录](https://github.com/tlyanyu/multiPlatformMusicApi/tree/main/platforms/netease/module)
- [NeteaseCloudMusicApi 官方文档](https://neteasecloudmusicapi.js.org/)

## 相关文档

- [快速开始](Quick-Start)
- [认证说明](Authentication)
- [API 概览](API-Overview)

