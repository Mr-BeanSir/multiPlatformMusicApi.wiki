# 酷狗音乐 API 文档

酷狗音乐平台支持 151+ 个 API 接口，涵盖搜索、歌曲、专辑、歌手、歌单、评论、视频、用户、FM、场景音乐等功能。

## 基本说明

所有接口都需要添加 `platform=kugou` 参数。

```
http://localhost:3000/{接口}?{参数}&platform=kugou
```

## 平台类型

酷狗音乐支持两种平台模式：
- `default` - 普通版（默认）
- `lite` - 精简版（概念版）

通过环境变量设置：
```bash
export KUGOU_PLATFORM=lite
```

## 🔍 搜索

### 搜索

`/search`

**说明：** 搜索歌曲、专辑、歌手、歌单、歌词、MV

**必选参数：**
- `keywords` : 关键词

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30
- `type`: 搜索类型，默认为 song
  - `song`: 单曲
  - `album`: 专辑
  - `author`: 歌手
  - `special`: 歌单
  - `lyric`: 歌词
  - `mv`: MV

**接口示例：**
```
/search?keywords=周杰伦&platform=kugou
/search?keywords=周杰伦&type=author&platform=kugou
```

### 混合搜索

`/search/mixed`

**说明：** 混合搜索，返回多种类型结果

**必选参数：**
- `keywords` : 关键词

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/search/mixed?keywords=周杰伦&platform=kugou
```

### 复杂搜索

`/search/complex`

**说明：** 复杂搜索

**必选参数：**
- `keywords` : 关键词

**可选参数：**
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/search/complex?keywords=周杰伦&platform=kugou
```

### 歌词搜索

`/search/lyric`

**说明：** 歌词搜索

**必选参数：**
- `keywords` : 关键词

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/search/lyric?keywords=海阔天空&platform=kugou
```

### 默认搜索关键词

`/search/default`

**说明：** 获取默认搜索关键词

**接口示例：**
```
/search/default?platform=kugou
```

### 热搜列表

`/search/hot`

**说明：** 获取热门搜索列表

**接口示例：**
```
/search/hot?platform=kugou
```

### 搜索建议

`/search/suggest`

**说明：** 搜索建议

**必选参数：**
- `keywords` : 关键词

**接口示例：**
```
/search/suggest?keywords=周杰伦&platform=kugou
```

## 🎵 歌曲

### 音频信息

`/audio`

**说明：** 获取音频信息

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/audio?hash=XXXXX&platform=kugou
```

### 歌曲播放地址

`/song/url` 或 `/song/url/new`

**说明：** 获取歌曲播放地址

**必选参数：**
- `hash` : 音频 hash

**可选参数：**
- `album_id` : 专辑 ID
- `quality` : 音质，可选值：
  - `128` - 普通音质
  - `320` - 高音质
  - `flac` - 无损音质
  - `piano` - 钢琴魔法音乐
  - `acappella` - 人声分离
  - `subwoofer` - 低音炮
  - `ancient` - 尤克里里
  - `dj` - DJ版
- `free_part` : 是否返回试听部分（仅部分歌曲）

**接口示例：**
```
/song/url?hash=XXXXX&platform=kugou
/song/url/new?hash=XXXXX&quality=320&platform=kugou
```

### 歌词

`/lyric`

**说明：** 获取歌词

**必选参数：**
- `hash` : 音频 hash
- `album_audio_id` : 专辑音频 ID

**接口示例：**
```
/lyric?hash=XXXXX&album_audio_id=12345&platform=kugou
```

### 歌曲高潮部分

`/song/climax`

**说明：** 获取歌曲高潮部分

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/song/climax?hash=XXXXX&platform=kugou
```

### 相关音频

`/audio/related`

**说明：** 获取相关音频

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/audio/related?hash=XXXXX&platform=kugou
```

### 音频伴奏信息

`/audio/accompany/matching`

**说明：** 获取音频伴奏信息

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/audio/accompany/matching?hash=XXXXX&platform=kugou
```

### 音频K歌数量

`/audio/ktv/total`

**说明：** 获取音频K歌数量

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/audio/ktv/total?hash=XXXXX&platform=kugou
```

### 获取音乐MV

`/kmr/audio/mv`

**说明：** 获取音乐对应的MV

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/kmr/audio/mv?hash=XXXXX&platform=kugou
```

### 歌曲排行

`/song/ranking`

**说明：** 获取歌曲排行

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/song/ranking?hash=XXXXX&platform=kugou
```

### 歌曲排行筛选

`/song/ranking/filter`

**说明：** 歌曲排行筛选

**接口示例：**
```
/song/ranking/filter?platform=kugou
```

## 📀 专辑

### 专辑信息

`/album`

**说明：** 获取专辑信息

**必选参数：**
- `albumid` : 专辑 ID

**接口示例：**
```
/album?albumid=12345&platform=kugou
```

### 专辑详情

`/album/detail`

**说明：** 获取专辑详情

**必选参数：**
- `albumid` : 专辑 ID

**接口示例：**
```
/album/detail?albumid=12345&platform=kugou
```

### 专辑歌曲列表

`/album/songs`

**说明：** 获取专辑歌曲列表

**必选参数：**
- `albumid` : 专辑 ID

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/album/songs?albumid=12345&platform=kugou
```

### 专辑商店

`/album/shop`

**说明：** 获取专辑商店信息

**必选参数：**
- `albumid` : 专辑 ID

**接口示例：**
```
/album/shop?albumid=12345&platform=kugou
```

### 热门专辑

`/top/album`

**说明：** 获取热门专辑

**可选参数：**
- `area` : 地区，1=华语，2=欧美，3=日韩
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/top/album?area=1&platform=kugou
```

## 🎤 歌手

### 歌手列表

`/singer/list`

**说明：** 获取歌手列表

**可选参数：**
- `classid` : 分类 ID
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/singer/list?classid=1&platform=kugou
```

### 歌手详情

`/artist/detail`

**说明：** 获取歌手详情

**必选参数：**
- `singerid` : 歌手 ID

**接口示例：**
```
/artist/detail?singerid=12345&platform=kugou
```

### 歌手专辑

`/artist/albums`

**说明：** 获取歌手专辑列表

**必选参数：**
- `singerid` : 歌手 ID

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/artist/albums?singerid=12345&platform=kugou
```

### 歌手歌曲

`/artist/audios`

**说明：** 获取歌手歌曲

**必选参数：**
- `singerid` : 歌手 ID

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/artist/audios?singerid=12345&platform=kugou
```

### 歌手视频

`/artist/videos`

**说明：** 获取歌手视频

**必选参数：**
- `singerid` : 歌手 ID

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/artist/videos?singerid=12345&platform=kugou
```

### 歌手荣誉

`/artist/honour`

**说明：** 获取歌手荣誉

**必选参数：**
- `singerid` : 歌手 ID

**接口示例：**
```
/artist/honour?singerid=12345&platform=kugou
```

### 关注歌手

`/artist/follow`

**说明：** 关注歌手（需要登录）

**必选参数：**
- `singerid` : 歌手 ID

**接口示例：**
```
/artist/follow?singerid=12345&platform=kugou
```

### 取消关注歌手

`/artist/unfollow`

**说明：** 取消关注歌手（需要登录）

**必选参数：**
- `singerid` : 歌手 ID

**接口示例：**
```
/artist/unfollow?singerid=12345&platform=kugou
```

### 关注歌手新歌

`/artist/follow/newsongs`

**说明：** 获取关注歌手的新歌（需要登录）

**接口示例：**
```
/artist/follow/newsongs?platform=kugou
```

### 歌手分类列表

`/artist/lists`

**说明：** 获取歌手分类列表

**接口示例：**
```
/artist/lists?platform=kugou
```

## 📝 歌单

### 歌单详情

`/playlist/detail`

**说明：** 获取歌单详情

**必选参数：**
- `specialid` : 歌单 ID

**接口示例：**
```
/playlist/detail?specialid=12345&platform=kugou
```

### 歌单所有歌曲

`/playlist/track/all` 或 `/playlist/track/all/new`

**说明：** 获取歌单所有歌曲

**必选参数：**
- `specialid` : 歌单 ID

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/playlist/track/all?specialid=12345&platform=kugou
/playlist/track/all/new?specialid=12345&platform=kugou
```

### 歌单分类标签

`/playlist/tags`

**说明：** 获取歌单分类标签

**接口示例：**
```
/playlist/tags?platform=kugou
```

### 热门歌单

`/top/playlist`

**说明：** 获取热门歌单

**可选参数：**
- `tagid` : 标签 ID
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/top/playlist?tagid=1&platform=kugou
```

### 相似歌单

`/playlist/similar`

**说明：** 获取相似歌单

**必选参数：**
- `specialid` : 歌单 ID

**接口示例：**
```
/playlist/similar?specialid=12345&platform=kugou
```

### 添加歌单

`/playlist/add`

**说明：** 添加歌单（需要登录）

**必选参数：**
- `name` : 歌单名称

**接口示例：**
```
/playlist/add?name=我的歌单&platform=kugou
```

### 删除歌单

`/playlist/del`

**说明：** 删除歌单（需要登录）

**必选参数：**
- `specialid` : 歌单 ID

**接口示例：**
```
/playlist/del?specialid=12345&platform=kugou
```

### 添加歌曲到歌单

`/playlist/tracks/add`

**说明：** 添加歌曲到歌单（需要登录）

**必选参数：**
- `specialid` : 歌单 ID
- `hash` : 歌曲 hash

**接口示例：**
```
/playlist/tracks/add?specialid=12345&hash=XXXXX&platform=kugou
```

### 从歌单删除歌曲

`/playlist/tracks/del`

**说明：** 从歌单删除歌曲（需要登录）

**必选参数：**
- `specialid` : 歌单 ID
- `hash` : 歌曲 hash

**接口示例：**
```
/playlist/tracks/del?specialid=12345&hash=XXXXX&platform=kugou
```

### 音效歌单

`/playlist/effect`

**说明：** 获取音效歌单

**接口示例：**
```
/playlist/effect?platform=kugou
```

## 📊 排行榜

### 排行榜列表

`/rank/list`

**说明：** 获取排行榜列表

**接口示例：**
```
/rank/list?platform=kugou
```

### 排行榜信息

`/rank/info`

**说明：** 获取排行榜信息

**必选参数：**
- `rankid` : 排行榜 ID

**接口示例：**
```
/rank/info?rankid=8888&platform=kugou
```

### 排行榜Top

`/rank/top`

**说明：** 获取排行榜推荐列表

**接口示例：**
```
/rank/top?platform=kugou
```

### 排行榜往期列表

`/rank/vol`

**说明：** 获取排行榜往期列表

**必选参数：**
- `rankid` : 排行榜 ID

**接口示例：**
```
/rank/vol?rankid=8888&platform=kugou
```

### 排行榜歌曲列表

`/rank/audio`

**说明：** 获取排行榜歌曲列表

**必选参数：**
- `rankid` : 排行榜 ID

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/rank/audio?rankid=8888&platform=kugou
```

### 热门歌曲

`/top/song`

**说明：** 获取热门歌曲

**可选参数：**
- `area` : 地区
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/top/song?platform=kugou
```

### 顶部卡片

`/top/card`

**说明：** 获取顶部卡片

**接口示例：**
```
/top/card?platform=kugou
```

### IP榜单

`/top/ip`

**说明：** 获取IP榜单

**接口示例：**
```
/top/ip?platform=kugou
```

## 🎬 视频/MV

### 视频详情

`/video/detail`

**说明：** 获取视频详情

**必选参数：**
- `hash` : 视频 hash

**接口示例：**
```
/video/detail?hash=XXXXX&platform=kugou
```

### 视频播放地址

`/video/url`

**说明：** 获取视频播放地址

**必选参数：**
- `hash` : 视频 hash

**可选参数：**
- `quality` : 清晰度

**接口示例：**
```
/video/url?hash=XXXXX&platform=kugou
```

### 视频权限

`/video/privilege`

**说明：** 获取视频权限信息

**必选参数：**
- `hash` : 视频 hash

**接口示例：**
```
/video/privilege?hash=XXXXX&platform=kugou
```

## 💬 评论

### 歌曲评论

`/comment/music`

**说明：** 获取歌曲评论

**必选参数：**
- `hash` : 音频 hash

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/comment/music?hash=XXXXX&platform=kugou
```

### 按分类返回评论

`/comment/music/classify`

**说明：** 按分类返回歌曲评论

**必选参数：**
- `hash` : 音频 hash

**可选参数：**
- `type` : 评论类型
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/comment/music/classify?hash=XXXXX&platform=kugou
```

### 按热词返回评论

`/comment/music/hotword`

**说明：** 按热词返回歌曲评论

**必选参数：**
- `hash` : 音频 hash

**可选参数：**
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/comment/music/hotword?hash=XXXXX&platform=kugou
```

### 专辑评论

`/comment/album`

**说明：** 获取专辑评论

**必选参数：**
- `albumid` : 专辑 ID

**可选参数：**
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/comment/album?albumid=12345&platform=kugou
```

### 歌单评论

`/comment/playlist`

**说明：** 获取歌单评论

**必选参数：**
- `specialid` : 歌单 ID

**可选参数：**
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/comment/playlist?specialid=12345&platform=kugou
```

### 楼层评论

`/comment/floor`

**说明：** 获取楼层评论

**必选参数：**
- `commentid` : 评论 ID

**可选参数：**
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/comment/floor?commentid=12345&platform=kugou
```

### 评论数量

`/comment/count`

**说明：** 获取评论数量

**必选参数：**
- `hash` : 音频 hash

**接口示例：**
```
/comment/count?hash=XXXXX&platform=kugou
```

## 👤 用户

### 用户详情

`/user/detail`

**说明：** 获取用户详情（需要登录）

**接口示例：**
```
/user/detail?platform=kugou
```

### 用户歌单

`/user/playlist`

**说明：** 获取用户歌单（需要登录）

**可选参数：**
- `page` : 页码，默认为 1
- `pagesize` : 每页数量，默认为 30

**接口示例：**
```
/user/playlist?platform=kugou
```

### 用户关注列表

`/user/follow`

**说明：** 获取用户关注列表（需要登录）

**接口示例：**
```
/user/follow?platform=kugou
```

### 用户播放历史

`/user/history`

**说明：** 获取用户播放历史（需要登录）

**接口示例：**
```
/user/history?platform=kugou
```

### 用户听歌排行

`/user/listen`

**说明：** 获取用户听歌排行（需要登录）

**接口示例：**
```
/user/listen?platform=kugou
```

### 用户VIP详情

`/user/vip/detail`

**说明：** 获取用户VIP详情（需要登录）

**接口示例：**
```
/user/vip/detail?platform=kugou
```

### 用户云盘

`/user/cloud`

**说明：** 获取用户云盘（需要登录）

**可选参数：**
- `page` : 页码
- `pagesize` : 每页数量

**接口示例：**
```
/user/cloud?platform=kugou
```

### 用户云盘URL

`/user/cloud/url`

**说明：** 获取用户云盘歌曲播放地址（需要登录）

**必选参数：**
- `hash` : 歌曲 hash

**接口示例：**
```
/user/cloud/url?hash=XXXXX&platform=kugou
```

### 用户视频收藏

`/user/video/collect`

**说明：** 获取用户收藏的视频（需要登录）

**接口示例：**
```
/user/video/collect?platform=kugou
```

### 用户视频喜欢

`/user/video/love`

**说明：** 获取用户喜欢的视频（需要登录）

**接口示例：**
```
/user/video/love?platform=kugou
```

## 🔐 登录

### 手机号登录

`/login/cellphone`

**说明：** 手机号登录

**必选参数：**
- `phone` : 手机号码
- `code` : 验证码

**接口示例：**
```
/login/cellphone?phone=13800138000&code=123456&platform=kugou
```

### 发送验证码

`/captcha/sent`

**说明：** 发送验证码

**必选参数：**
- `phone` : 手机号码

**接口示例：**
```
/captcha/sent?phone=13800138000&platform=kugou
```

### 二维码登录

详见 [认证说明](Authentication#酷狗音乐认证) 文档。

**1. 获取二维码 key**

```
/login/qr/key?platform=kugou
```

**2. 创建二维码**

```
/login/qr/create?key=YOUR_KEY&platform=kugou
```

**3. 轮询检查登录状态**

```
/login/qr/check?key=YOUR_KEY&platform=kugou
```

### 微信登录

**1. 创建微信登录**

```
/login/wx/create?platform=kugou
```

**2. 检查登录状态**

```
/login/wx/check?key=YOUR_KEY&platform=kugou
```

### Token登录

`/login/token`

**说明：** Token登录

**必选参数：**
- `token` : 用户token
- `userid` : 用户ID

**接口示例：**
```
/login/token?token=xxx&userid=123456&platform=kugou
```

### 获取设备ID

`/register/dev`

**说明：** 获取设备ID

**接口示例：**
```
/register/dev?platform=kugou
```

## 📻 电台/频道

### PC电台

`/pc/diantai`

**说明：** 获取PC电台

**接口示例：**
```
/pc/diantai?platform=kugou
```

### FM分类

`/fm/class`

**说明：** 获取FM分类

**接口示例：**
```
/fm/class?platform=kugou
```

### FM推荐

`/fm/recommend`

**说明：** 获取FM推荐

**接口示例：**
```
/fm/recommend?platform=kugou
```

### FM图片

`/fm/image`

**说明：** 获取FM图片

**必选参数：**
- `fmid` : FM ID

**接口示例：**
```
/fm/image?fmid=12345&platform=kugou
```

### FM歌曲列表

`/fm/songs`

**说明：** 获取FM歌曲列表

**必选参数：**
- `fmid` : FM ID

**接口示例：**
```
/fm/songs?fmid=12345&platform=kugou
```

## 🎲 推荐

### 每日推荐

`/everyday/recommend`

**说明：** 获取每日推荐

**接口示例：**
```
/everyday/recommend?platform=kugou
```

### 历史推荐

`/everyday/history`

**说明：** 获取历史推荐

**接口示例：**
```
/everyday/history?platform=kugou
```

### 风格推荐

`/everyday/style/recommend`

**说明：** 获取风格推荐

**接口示例：**
```
/everyday/style/recommend?platform=kugou
```

### 每日好友

`/everyday/friend`

**说明：** 获取每日好友

**接口示例：**
```
/everyday/friend?platform=kugou
```

### 推荐歌曲

`/recommend/songs`

**说明：** 获取推荐歌曲

**接口示例：**
```
/recommend/songs?platform=kugou
```

### AI推荐

`/ai/recommend`

**说明：** 获取AI推荐

**接口示例：**
```
/ai/recommend?platform=kugou
```

### 私人FM

`/personal/fm`

**说明：** 获取私人FM

**接口示例：**
```
/personal/fm?platform=kugou
```

### 刷刷

`/brush`

**说明：** 获取刷刷（类似抖音的短视频音乐）

**接口示例：**
```
/brush?platform=kugou
```

## 🏷️ 场景音乐

### 场景音乐列表

`/scene/lists` 或 `/scene/lists/v2`

**说明：** 获取场景音乐列表

**接口示例：**
```
/scene/lists?platform=kugou
/scene/lists/v2?platform=kugou
```

### 场景音乐

`/scene/music`

**说明：** 获取场景音乐

**必选参数：**
- `sceneid` : 场景 ID

**接口示例：**
```
/scene/music?sceneid=12345&platform=kugou
```

### 场景音乐详情

`/scene/music`

**说明：** 获取场景音乐详情

**必选参数：**
- `sceneid` : 场景 ID

**接口示例：**
```
/scene/music?sceneid=12345&platform=kugou
```

### 场景模块信息

`/scene/module/info`

**说明：** 获取场景模块信息

**接口示例：**
```
/scene/module/info?platform=kugou
```

### 场景模块

`/scene/module`

**说明：** 获取场景模块

**接口示例：**
```
/scene/module?platform=kugou
```

### 场景音乐歌单列表

`/scene/collection/list`

**说明：** 获取场景音乐歌单列表

**必选参数：**
- `sceneid` : 场景 ID

**接口示例：**
```
/scene/collection/list?sceneid=12345&platform=kugou
```

### 场景音乐视频列表

`/scene/video/list`

**说明：** 获取场景音乐视频列表

**必选参数：**
- `sceneid` : 场景 ID

**接口示例：**
```
/scene/video/list?sceneid=12345&platform=kugou
```

### 场景音乐音频列表

`/scene/audio/list`

**说明：** 获取场景音乐音频列表

**必选参数：**
- `sceneid` : 场景 ID

**接口示例：**
```
/scene/audio/list?sceneid=12345&platform=kugou
```

## 🎨 主题音乐

### 主题音乐

`/theme/music`

**说明：** 获取主题音乐

**接口示例：**
```
/theme/music?platform=kugou
```

### 主题音乐详情

`/theme/music/detail`

**说明：** 获取主题音乐详情

**必选参数：**
- `themeid` : 主题 ID

**接口示例：**
```
/theme/music/detail?themeid=12345&platform=kugou
```

### 主题歌单

`/theme/playlist`

**说明：** 获取主题歌单

**必选参数：**
- `themeid` : 主题 ID

**接口示例：**
```
/theme/playlist?themeid=12345&platform=kugou
```

### 主题歌单歌曲

`/theme/playlist/track`

**说明：** 获取主题歌单歌曲

**必选参数：**
- `themeid` : 主题 ID

**接口示例：**
```
/theme/playlist/track?themeid=12345&platform=kugou
```

## 📖 曲谱

### 歌曲曲谱

`/sheet/list`

**说明：** 获取歌曲曲谱列表

**必选参数：**
- `hash` : 歌曲 hash

**接口示例：**
```
/sheet/list?hash=XXXXX&platform=kugou
```

### 曲谱详情

`/sheet/detail`

**说明：** 获取曲谱详情

**必选参数：**
- `sheetid` : 曲谱 ID

**接口示例：**
```
/sheet/detail?sheetid=12345&platform=kugou
```

### 热门曲谱

`/sheet/hot`

**说明：** 获取热门曲谱

**接口示例：**
```
/sheet/hot?platform=kugou
```

### 曲谱合集

`/sheet/collection`

**说明：** 获取曲谱合集

**接口示例：**
```
/sheet/collection?platform=kugou
```

### 曲谱合集详情

`/sheet/collection/detail`

**说明：** 获取曲谱合集详情

**必选参数：**
- `collectionid` : 合集 ID

**接口示例：**
```
/sheet/collection/detail?collectionid=12345&platform=kugou
```

## 📚 听书（长音频）

### 听书每日推荐

`/longaudio/daily/recommend`

**说明：** 获取听书每日推荐

**接口示例：**
```
/longaudio/daily/recommend?platform=kugou
```

### 听书排行榜推荐

`/longaudio/rank/recommend`

**说明：** 获取听书排行榜推荐

**接口示例：**
```
/longaudio/rank/recommend?platform=kugou
```

### 听书VIP推荐

`/longaudio/vip/recommend`

**说明：** 获取听书VIP推荐

**接口示例：**
```
/longaudio/vip/recommend?platform=kugou
```

### 听书每周推荐

`/longaudio/week/recommend`

**说明：** 获取听书每周推荐

**接口示例：**
```
/longaudio/week/recommend?platform=kugou
```

### 听书专辑详情

`/longaudio/album/detail`

**说明：** 获取听书专辑详情

**必选参数：**
- `albumid` : 专辑 ID

**接口示例：**
```
/longaudio/album/detail?albumid=12345&platform=kugou
```

### 听书专辑音频列表

`/longaudio/album/audios`

**说明：** 获取听书专辑音频列表

**必选参数：**
- `albumid` : 专辑 ID

**接口示例：**
```
/longaudio/album/audios?albumid=12345&platform=kugou
```

## 🎪 其他功能

### 乐库

`/yueku`

**说明：** 获取乐库

**接口示例：**
```
/yueku?platform=kugou
```

### 乐库banner

`/yueku/banner`

**说明：** 获取乐库banner

**接口示例：**
```
/yueku/banner?platform=kugou
```

### 乐库电台

`/yueku/fm`

**说明：** 获取乐库电台

**接口示例：**
```
/yueku/fm?platform=kugou
```

### 新歌速递

`/lastest/songs/listen`

**说明：** 获取新歌速递

**接口示例：**
```
/lastest/songs/listen?platform=kugou
```

### 获取图片

`/images`

**说明：** 获取图片

**必选参数：**
- `type` : 图片类型

**接口示例：**
```
/images?type=banner&platform=kugou
```

### 歌手和专辑图片

`/images/audio`

**说明：** 获取歌手和专辑图片

**必选参数：**
- `hash` : 歌曲 hash

**接口示例：**
```
/images/audio?hash=XXXXX&platform=kugou
```

### 提交播放历史

`/playhistory/upload`

**说明：** 提交播放历史（需要登录）

**必选参数：**
- `hash` : 歌曲 hash

**接口示例：**
```
/playhistory/upload?hash=XXXXX&platform=kugou
```

### 获取服务器时间

`/server/now`

**说明：** 获取服务器时间

**接口示例：**
```
/server/now?platform=kugou
```

### IP专区

`/ip`

**说明：** 获取IP专区

**接口示例：**
```
/ip?platform=kugou
```

### IP专区首页

`/ip/zone/home`

**说明：** 获取IP专区首页

**必选参数：**
- `ipid` : IP ID

**接口示例：**
```
/ip/zone/home?ipid=12345&platform=kugou
```

### IP专区详情

`/ip/zone`

**说明：** 获取IP专区详情

**必选参数：**
- `ipid` : IP ID

**接口示例：**
```
/ip/zone?ipid=12345&platform=kugou
```

### IP歌单

`/ip/playlist`

**说明：** 获取IP歌单

**必选参数：**
- `ipid` : IP ID

**接口示例：**
```
/ip/playlist?ipid=12345&platform=kugou
```

### IP详情

`/ip/dateil`

**说明：** 获取IP详情

**必选参数：**
- `ipid` : IP ID

**接口示例：**
```
/ip/dateil?ipid=12345&platform=kugou
```

### 收藏数量

`/favorite/count`

**说明：** 获取收藏数量（需要登录）

**接口示例：**
```
/favorite/count?platform=kugou
```

## 完整接口列表

酷狗音乐平台共支持 151+ 个接口。完整接口列表请参考：

- [项目源码 - kugou/module 目录](https://github.com/tlyanyu/multiPlatformMusicApi/tree/main/platforms/kugou/module)
- [酷狗音乐 README](https://github.com/tlyanyu/multiPlatformMusicApi/blob/main/platforms/kugou/README.md)

## 注意事项

### 1. ID 格式

酷狗音乐主要使用以下 ID：
- `hash` - 歌曲 hash（最常用的歌曲标识）
- `album_audio_id` - 专辑音频 ID
- `albumid` - 专辑 ID
- `singerid` - 歌手 ID
- `specialid` - 歌单 ID

### 2. 平台类型

酷狗支持两种平台模式：
- `default` - 普通版（默认）
- `lite` - 精简版（概念版）

不同版本的平台 token 不通用。

### 3. 认证要求

需要登录的接口需要提供：
- `token` - 用户token
- `userid` - 用户ID
- `dfid` - 设备ID（可选但推荐）

详见 [认证说明](Authentication#酷狗音乐认证) 文档。

### 4. 特色功能

酷狗音乐独有的功能：
- **场景音乐** - 根据不同场景推荐音乐
- **主题音乐** - 主题化的音乐集合
- **听书** - 长音频内容（有声书等）
- **曲谱** - 吉他、钢琴等乐器曲谱
- **刷刷** - 短视频音乐推荐
- **魔法音乐** - 特殊音效版本（钢琴版、人声分离等）

## 相关文档

- [快速开始](Quick-Start)
- [认证说明](Authentication)
- [API 概览](API-Overview)
- [网易云音乐 API](Netease-API)
- [QQ音乐 API](QQMusic-API)

