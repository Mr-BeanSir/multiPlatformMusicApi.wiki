# 网易云音乐 API 概览

网易云音乐平台支持 **362+ 个 API 接口**，是功能最全面的音乐平台 API。

## 📚 快速导航

### 核心功能模块

| 模块 | 接口数 | 说明 | 文档链接 |
|------|:------:|------|---------|
| 🔍 搜索 | 7 | 搜索歌曲、专辑、歌手、歌单、用户、MV、歌词等 | [查看文档](Netease-API-Search) |
| 🎵 歌曲 | 25 | 歌曲详情、播放地址、歌词、喜欢等 | [查看文档](Netease-API-Song) |
| 📀 专辑 | 13 | 专辑详情、新碟、收藏等 | [查看文档](Netease-API-Album) |
| 🎤 歌手 | 16 | 歌手详情、专辑、歌曲、MV、收藏等 | [查看文档](Netease-API-Artist) |
| 📝 歌单 | 30 | 歌单详情、创建、编辑、收藏等 | [查看文档](Netease-API-Playlist) |
| 💬 评论 | 10 | 评论查看、发布、点赞、回复等 | [查看文档](Netease-API-Comment) |
| 👤 用户 | 25 | 用户信息、歌单、关注、播放记录等 | [查看文档](Netease-API-User) |

### 扩展功能模块

| 模块 | 接口数 | 说明 | 文档链接 |
|------|:------:|------|---------|
| 📊 排行榜 | 8 | 各类音乐排行榜 | [查看文档](Netease-API-Other#排行榜) |
| 🎬 MV | 10 | MV详情、播放、收藏等 | [查看文档](Netease-API-Other#mv) |
| 📺 视频 | 8 | 视频详情、播放、收藏等 | [查看文档](Netease-API-Other#视频) |
| 📻 电台 | 22 | 电台分类、节目、订阅等 | [查看文档](Netease-API-Other#电台) |
| 🎲 推荐 | 15 | 每日推荐、私人FM、个性化推荐等 | [查看文档](Netease-API-Other#推荐) |
| 🔐 登录 | 12 | 手机登录、二维码登录、刷新等 | [查看文档](Netease-API-Other#登录) |
| ☁️ 云盘 | 8 | 云盘上传、下载、管理等 | [查看文档](Netease-API-Other#云盘) |
| 💎 云贝 | 11 | 云贝签到、任务、商城等 | [查看文档](Netease-API-Other#云贝) |
| 🎸 音乐人 | 8 | 音乐人数据、任务等 | [查看文档](Netease-API-Other#音乐人) |
| 👑 VIP | 8 | VIP信息、成长值、任务等 | [查看文档](Netease-API-Other#vip) |
| 📱 其他 | 81 | 消息、动态、听歌识曲、风格偏好等 | [查看文档](Netease-API-Other#其他功能) |

## 🚀 快速开始

### 基本用法

所有网易云音乐接口都需要添加 `platform=netease` 参数：

```bash
http://localhost:3000/{接口}?{参数}&platform=netease
```

### 示例

```bash
# 搜索歌曲
curl "http://localhost:3000/search?keywords=周杰伦&platform=netease"

# 获取歌曲详情
curl "http://localhost:3000/song/detail?ids=347230&platform=netease"

# 获取歌词
curl "http://localhost:3000/lyric?id=347230&platform=netease"

# 获取歌单详情
curl "http://localhost:3000/playlist/detail?id=24381616&platform=netease"
```

## 📖 通用规则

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

### 分页参数

大多数列表接口支持分页：

- `limit` - 返回数量，默认 30
- `offset` - 偏移量，默认 0
- 计算方式：`offset = (page - 1) * limit`

### 搜索类型

搜索接口的 `type` 参数：

| 值 | 说明 |
|----|------|
| 1 | 单曲 |
| 10 | 专辑 |
| 100 | 歌手 |
| 1000 | 歌单 |
| 1002 | 用户 |
| 1004 | MV |
| 1006 | 歌词 |
| 1009 | 电台 |
| 1014 | 视频 |
| 2000 | 声音 |

### 认证说明

部分接口需要登录认证，需要提供 `MUSIC_U` Cookie。详见 [认证说明](Authentication#网易云音乐认证)。

**需要登录的功能：**
- 用户信息查询
- 歌单创建/编辑
- 收藏/取消收藏
- 评论发布/点赞
- 每日推荐
- 云盘操作
- 签到/任务

## 🔍 接口索引

### 按字母顺序

<details>
<summary>A - C</summary>

- `/activate/init/profile` - 初始化个人信息
- `/aidj/content/rcmd` - AI DJ 内容推荐
- `/album` - 专辑内容
- `/album/detail` - 专辑详情
- `/album/detail/dynamic` - 专辑详情动态
- `/album/list` - 专辑列表
- `/album/list/style` - 风格专辑列表
- `/album/new` - 所有新碟
- `/album/newest` - 最新专辑
- `/album/privilege` - 专辑权限
- `/album/songsaleboard` - 专辑销售榜
- `/album/sub` - 收藏/取消收藏专辑
- `/album/sublist` - 已收藏专辑列表
- `/artist/album` - 歌手专辑列表
- `/artist/desc` - 歌手描述
- `/artist/detail` - 歌手详情
- `/artist/detail/dynamic` - 歌手详情动态
- `/artist/fans` - 歌手粉丝
- `/artist/follow/count` - 歌手关注数
- `/artist/list` - 歌手分类列表
- `/artist/mv` - 歌手MV
- `/artist/new/mv` - 歌手最新MV
- `/artist/new/song` - 歌手新歌
- `/artist/songs` - 歌手全部歌曲
- `/artist/sub` - 收藏/取消收藏歌手
- `/artist/sublist` - 收藏的歌手列表
- `/artist/top/song` - 歌手热门歌曲
- `/artist/video` - 歌手视频
- `/artists` - 歌手单曲
- `/audio/match` - 音频匹配
- `/avatar/upload` - 头像上传
- `/banner` - 首页banner
- `/batch` - 批量请求
- `/broadcast/*` - 播客相关
- `/calendar` - 音乐日历
- `/captcha/sent` - 发送验证码
- `/captcha/verify` - 验证码验证
- `/cellphone/existence/check` - 手机号检查
- `/check/music` - 检查音乐
- `/cloud` - 云盘数据
- `/cloud/import` - 云盘导入
- `/cloud/match` - 云盘匹配
- `/cloudsearch` - 云搜索
- `/comment/*` - 评论相关
- `/countries/code/list` - 国家代码列表
- `/creator/authinfo/get` - 创作者认证信息

</details>

<details>
<summary>D - L</summary>

- `/daily/signin` - 每日签到
- `/digitalAlbum/*` - 数字专辑相关
- `/dj/*` - 电台相关（22个接口）
- `/event` - 动态
- `/event/del` - 删除动态
- `/event/forward` - 转发动态
- `/fanscenter/*` - 粉丝中心相关
- `/fm/trash` - FM垃圾桶
- `/follow` - 关注/取关用户
- `/history/recommend/songs` - 历史推荐歌曲
- `/history/recommend/songs/detail` - 历史推荐歌曲详情
- `/homepage/*` - 首页相关
- `/hot/topic` - 热门话题
- `/like` - 喜欢音乐
- `/likelist` - 喜欢音乐列表
- `/listen/data/*` - 听歌数据相关
- `/listentogether/*` - 一起听相关
- `/login` - 登录
- `/login/cellphone` - 手机号登录
- `/login/qr/*` - 二维码登录相关
- `/login/refresh` - 刷新登录
- `/login/status` - 登录状态
- `/logout` - 退出登录
- `/lyric` - 歌词
- `/lyric/new` - 新版歌词

</details>

<details>
<summary>M - S</summary>

- `/mlog/*` - Mlog相关
- `/msg/*` - 消息相关
- `/music/first/listen/info` - 首次听歌信息
- `/musician/*` - 音乐人相关
- `/mv/*` - MV相关（10个接口）
- `/nickname/check` - 昵称检查
- `/personal/fm` - 私人FM
- `/personal/fm/mode` - 私人FM模式
- `/personalized` - 推荐歌单
- `/personalized/djprogram` - 推荐电台
- `/personalized/mv` - 推荐MV
- `/personalized/newsong` - 推荐新歌
- `/personalized/privatecontent` - 独家放送
- `/personalized/privatecontent/list` - 独家放送列表
- `/pl/count` - 歌单计数
- `/playlist/*` - 歌单相关（30个接口）
- `/playmode/intelligence/list` - 心动模式/智能播放
- `/playmode/song/vector` - 歌曲向量
- `/program/recommend` - 节目推荐
- `/rebind` - 重新绑定
- `/recent/listen/list` - 最近听歌列表
- `/recommend/resource` - 每日推荐歌单
- `/recommend/songs` - 每日推荐歌曲
- `/recommend/songs/dislike` - 不喜欢推荐歌曲
- `/record/recent/*` - 最近记录相关
- `/register/anonimous` - 匿名注册
- `/register/cellphone` - 手机号注册
- `/related/allvideo` - 相关视频
- `/related/playlist` - 相似歌单
- `/resource/like` - 资源点赞
- `/scrobble` - 听歌打卡
- `/search` - 搜索
- `/search/default` - 默认搜索关键词
- `/search/hot` - 热搜列表
- `/search/hot/detail` - 热搜详细
- `/search/match` - 搜索匹配
- `/search/multimatch` - 搜索多重匹配
- `/search/suggest` - 搜索建议
- `/send/*` - 发送相关
- `/setting` - 设置
- `/share/resource` - 分享资源
- `/sheet/*` - 曲谱相关
- `/sign/happy/info` - 签到幸福信息
- `/signin/progress` - 签到进度
- `/simi/*` - 相似推荐相关
- `/song/*` - 歌曲相关（25个接口）
- `/starpick/comments/summary` - 星评论摘要
- `/style/*` - 风格相关
- `/summary/annual` - 年度总结

</details>

<details>
<summary>T - Z</summary>

- `/threshold/detail/get` - 阈值详情
- `/top/album` - 热门专辑
- `/top/artists` - 热门歌手
- `/top/list` - 排行榜
- `/top/mv` - MV排行榜
- `/top/playlist` - 歌单广场
- `/top/playlist/highquality` - 精品歌单
- `/top/song` - 新歌榜
- `/topic/*` - 话题相关
- `/toplist` - 所有榜单
- `/toplist/artist` - 歌手榜
- `/toplist/detail` - 榜单详情
- `/toplist/detail/v2` - 榜单详情v2
- `/ugc/*` - UGC相关
- `/user/*` - 用户相关（25个接口）
- `/verify/*` - 验证相关
- `/video/*` - 视频相关（8个接口）
- `/vip/*` - VIP相关
- `/voice/*` - 声音相关
- `/voicelist/*` - 声音列表相关
- `/weblog` - Web日志
- `/yunbei` - 云贝
- `/yunbei/*` - 云贝相关（11个接口）

</details>

## 💡 使用建议

### 1. 接口选择

- **基础功能**：优先使用搜索、歌曲、专辑、歌手、歌单等核心接口
- **个性化推荐**：使用每日推荐、私人FM、个性化推荐等
- **社交功能**：使用评论、动态、关注等接口
- **高级功能**：云盘、音乐人、VIP等适用于特定场景

### 2. 性能优化

- 使用缓存减少重复请求
- 批量接口优于多次单个请求
- 合理设置分页参数

### 3. 错误处理

- 检查返回的 `code` 和 `status`
- 处理登录过期（401错误）
- 处理限流（429错误）

## 🔗 相关文档

- [快速开始](Quick-Start) - 安装和配置
- [认证说明](Authentication) - 登录和认证
- [API 概览](API-Overview) - 多平台对比
- [QQ音乐 API](QQMusic-API-Overview) - QQ音乐接口
- [酷狗音乐 API](KuGou-API-Overview) - 酷狗音乐接口

## 📝 注意事项

1. **版权限制**：部分歌曲可能因版权原因无法播放
2. **登录状态**：建议定期刷新登录状态（每天一次）
3. **请求限制**：避免频繁请求，建议添加请求间隔
4. **数据准确性**：接口返回数据以实际为准
5. **接口变更**：官方可能调整接口，请及时更新

## ⚠️ 免责声明

- 本项目仅供学习交流使用
- 所有音乐版权归网易云音乐所有
- 请勿用于商业用途

