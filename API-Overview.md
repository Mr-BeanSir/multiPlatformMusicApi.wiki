# API 概览

本文档提供所有支持的 API 接口总览。

## 通用规则

### 平台参数

所有接口都需要添加 `platform` 参数来指定音乐平台：

```
platform=netease  # 网易云音乐（默认）
platform=qqmusic  # QQ音乐
platform=kugou    # 酷狗音乐
```

### 响应格式

所有接口返回统一的 JSON 格式：

```json
{
  "code": 200,
  "status": "success",
  "data": {
    // 具体数据
  }
}
```

错误响应：

```json
{
  "code": 400,
  "status": "error",
  "message": "错误信息"
}
```

## 接口分类

### 🔍 搜索相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/search` | 搜索（歌曲/专辑/歌手等） | ✅ | ✅ | ✅ |
| `/cloudsearch` | 云搜索 | ✅ | ✅ | ❌ |
| `/search/hot` | 热搜列表 | ✅ | ❌ | ✅ |
| `/search/hot/detail` | 热搜详细 | ✅ | ✅ | ❌ |
| `/search/suggest` | 搜索建议 | ✅ | ✅ | ✅ |
| `/search/default` | 默认搜索关键词 | ✅ | ✅ | ✅ |
| `/search/multimatch` | 多类型搜索 | ✅ | ❌ | ❌ |
| `/search/lyric` | 歌词搜索 | ❌ | ❌ | ✅ |

### 🎵 歌曲相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/song/detail` | 歌曲详情 | ✅ | ✅ | ❌ |
| `/song/url` | 歌曲播放地址 | ✅ | ✅ | ✅ |
| `/song/url/v1` | 歌曲播放地址v1 | ✅ | ✅ | ❌ |
| `/audio` | 音频信息 | ❌ | ❌ | ✅ |
| `/audio/related` | 相关音频 | ❌ | ❌ | ✅ |
| `/song/chorus` | 歌曲副歌部分 | ✅ | ✅ | ❌ |
| `/song/climax` | 歌曲高潮部分 | ❌ | ❌ | ✅ |
| `/lyric` | 歌词 | ✅ | ✅ | ✅ |
| `/lyric/new` | 新版歌词 | ✅ | ✅ | ❌ |

### 📀 专辑相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/album` | 专辑内容 | ✅ | ✅ | ✅ |
| `/album/detail` | 专辑详情 | ✅ | ❌ | ✅ |
| `/album/new` | 新专辑 | ✅ | ✅ | ❌ |
| `/album/newest` | 最新专辑 | ✅ | ❌ | ❌ |
| `/album/sub` | 收藏/取消收藏专辑 | ✅ | ✅ | ❌ |
| `/album/sublist` | 已收藏专辑列表 | ✅ | ✅ | ❌ |
| `/top/album` | 热门专辑 | ✅ | ❌ | ✅ |

### 🎤 歌手相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/artists` | 歌手单曲 | ✅ | ❌ | ❌ |
| `/artist/detail` | 歌手详情 | ✅ | ✅ | ✅ |
| `/artist/album` | 歌手专辑 | ✅ | ✅ | ❌ |
| `/artist/songs` | 歌手全部歌曲 | ✅ | ✅ | ❌ |
| `/artist/mv` | 歌手MV | ✅ | ✅ | ❌ |
| `/artist/list` | 歌手分类列表 | ✅ | ✅ | ❌ |
| `/artist/sub` | 收藏/取消收藏歌手 | ✅ | ✅ | ❌ |
| `/artist/sublist` | 收藏的歌手列表 | ✅ | ✅ | ❌ |
| `/top/artists` | 热门歌手 | ✅ | ✅ | ❌ |
| `/singer/list` | 歌手列表 | ❌ | ❌ | ✅ |

### 📝 歌单相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/playlist/detail` | 歌单详情 | ✅ | ✅ | ✅ |
| `/playlist/track/all` | 歌单所有歌曲 | ✅ | ✅ | ✅ |
| `/playlist/create` | 新建歌单 | ✅ | ✅ | ❌ |
| `/playlist/delete` | 删除歌单 | ✅ | ✅ | ❌ |
| `/playlist/update` | 更新歌单 | ✅ | ✅ | ❌ |
| `/playlist/tracks` | 添加/删除歌曲 | ✅ | ✅ | ❌ |
| `/playlist/subscribe` | 收藏/取消收藏歌单 | ✅ | ✅ | ❌ |
| `/playlist/catlist` | 歌单分类 | ✅ | ✅ | ❌ |
| `/top/playlist` | 歌单广场 | ✅ | ✅ | ✅ |
| `/personalized` | 推荐歌单 | ✅ | ✅ | ❌ |
| `/playlist/tags` | 歌单标签 | ❌ | ❌ | ✅ |

### 📊 排行榜相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/toplist` | 所有榜单 | ✅ | ✅ | ❌ |
| `/toplist/detail` | 榜单详情 | ✅ | ✅ | ❌ |
| `/top/song` | 新歌榜 | ✅ | ✅ | ✅ |
| `/top/list` | 排行榜 | ✅ | ❌ | ❌ |
| `/rank/list` | 排行榜列表 | ❌ | ❌ | ✅ |
| `/rank/info` | 排行榜信息 | ❌ | ❌ | ✅ |

### 🎬 MV/视频相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/mv/detail` | MV详情 | ✅ | ✅ | ❌ |
| `/mv/url` | MV播放地址 | ✅ | ✅ | ❌ |
| `/mv/all` | 全部MV | ✅ | ✅ | ❌ |
| `/mv/first` | 最新MV | ✅ | ❌ | ❌ |
| `/mv/sub` | 收藏/取消收藏MV | ✅ | ❌ | ❌ |
| `/mv/sublist` | 收藏的MV列表 | ✅ | ✅ | ❌ |
| `/video/detail` | 视频详情 | ✅ | ❌ | ✅ |
| `/video/url` | 视频播放地址 | ✅ | ❌ | ✅ |

### 💬 评论相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/comment/music` | 歌曲评论 | ✅ | ❌ | ✅ |
| `/comment/album` | 专辑评论 | ✅ | ❌ | ✅ |
| `/comment/playlist` | 歌单评论 | ✅ | ❌ | ✅ |
| `/comment/mv` | MV评论 | ✅ | ❌ | ❌ |
| `/comment/hot` | 热门评论 | ✅ | ✅ | ❌ |
| `/comment/new` | 最新评论 | ✅ | ✅ | ❌ |
| `/comment/floor` | 楼层评论 | ✅ | ❌ | ✅ |
| `/comment/like` | 点赞评论 | ✅ | ❌ | ❌ |

### 👤 用户相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/user/detail` | 用户详情 | ✅ | ✅ | ✅ |
| `/user/playlist` | 用户歌单 | ✅ | ✅ | ✅ |
| `/user/record` | 用户播放记录 | ✅ | ❌ | ❌ |
| `/user/follows` | 用户关注列表 | ✅ | ❌ | ❌ |
| `/user/followeds` | 用户粉丝列表 | ✅ | ❌ | ❌ |
| `/user/subcount` | 用户收藏计数 | ✅ | ✅ | ❌ |
| `/user/dj` | 用户电台 | ✅ | ❌ | ❌ |

### 🔐 登录相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/login/cellphone` | 手机号登录 | ✅ | ❌ | ✅ |
| `/login/qr/key` | 二维码登录key | ✅ | ✅ | ✅ |
| `/login/qr/create` | 创建二维码 | ✅ | ❌ | ✅ |
| `/login/qr/check` | 检查二维码状态 | ✅ | ✅ | ✅ |
| `/login/refresh` | 刷新登录 | ✅ | ✅ | ❌ |
| `/login/status` | 登录状态 | ✅ | ❌ | ❌ |
| `/logout` | 退出登录 | ✅ | ❌ | ❌ |

### 📻 电台相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/dj/banner` | 电台banner | ✅ | ❌ | ❌ |
| `/dj/catelist` | 电台分类 | ✅ | ❌ | ❌ |
| `/dj/recommend` | 电台推荐 | ✅ | ❌ | ❌ |
| `/dj/detail` | 电台详情 | ✅ | ❌ | ❌ |
| `/dj/program` | 电台节目 | ✅ | ❌ | ❌ |
| `/dj/sub` | 订阅/取消订阅电台 | ✅ | ❌ | ❌ |
| `/dj/sublist` | 订阅的电台列表 | ✅ | ✅ | ❌ |

### 🎲 推荐相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/recommend/songs` | 每日推荐歌曲 | ✅ | ✅ | ✅ |
| `/recommend/resource` | 每日推荐歌单 | ✅ | ❌ | ❌ |
| `/personal/fm` | 私人FM | ✅ | ✅ | ✅ |
| `/personalized` | 推荐歌单 | ✅ | ✅ | ❌ |
| `/personalized/newsong` | 推荐新歌 | ✅ | ❌ | ❌ |
| `/personalized/mv` | 推荐MV | ✅ | ❌ | ❌ |
| `/everyday/recommend` | 每日推荐 | ❌ | ❌ | ✅ |
| `/ai/recommend` | AI推荐 | ❌ | ❌ | ✅ |

### ❤️ 喜欢/收藏相关

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/like` | 喜欢音乐 | ✅ | ✅ | ❌ |
| `/likelist` | 喜欢音乐列表 | ✅ | ✅ | ❌ |
| `/fm/trash` | 垃圾桶 | ✅ | ✅ | ❌ |

### 🏷️ 其他功能

| 接口 | 说明 | 网易云 | QQ音乐 | 酷狗 |
|------|------|:------:|:------:|:----:|
| `/banner` | 首页banner | ✅ | ❌ | ❌ |
| `/captcha/sent` | 发送验证码 | ✅ | ❌ | ✅ |
| `/status` | 服务状态 | ✅ | ✅ | ✅ |

## 平台特有功能

### 酷狗音乐特有

- `/scene/lists` - 场景音乐列表
- `/scene/music` - 场景音乐
- `/theme/music` - 主题音乐
- `/youth/channel/all` - 青春频道
- `/brush` - 刷刷
- `/sheet/list` - 曲谱列表
- `/longaudio/daily/recommend` - 听书每日推荐

### 网易云音乐特有

- `/cloud` - 云盘
- `/yunbei` - 云贝
- `/musician/*` - 音乐人相关
- `/vip/*` - VIP相关

## 使用说明

### 1. 基本使用

```bash
curl "http://localhost:3000/{接口路径}?{参数}&platform={平台}"
```

### 2. 分页参数

大多数列表接口支持分页：

- `limit` - 每页数量（默认30）
- `offset` - 偏移量（默认0）
- `page` - 页码（部分接口使用）

### 3. 搜索类型

搜索接口的 `type` 参数：

- `1` - 单曲
- `10` - 专辑
- `100` - 歌手
- `1000` - 歌单
- `1002` - 用户
- `1004` - MV
- `1006` - 歌词
- `1009` - 电台
- `1014` - 视频

## 更多信息

查看各平台详细 API 文档：

- [网易云音乐 API](Netease-API)
- [QQ音乐 API](QQMusic-API)
- [酷狗音乐 API](KuGou-API)

