# 酷狗音乐 API - 其他功能

其他功能接口，包含推荐、排行榜、场景音乐、主题音乐、视频、FM等。

## 📑 接口分类

### 📊 排行榜相关
- `/rank/list` - 排行榜列表
- `/rank/info` - 排行榜信息
- `/rank/top` - 排行榜Top
- `/rank/audio` - 音频排行
- `/top/song` - 热门歌曲
- `/top/album` - 热门专辑

### 🎁 推荐相关
- `/everyday/recommend` - 每日推荐
- `/everyday/style/recommend` - 风格推荐
- `/recommend/songs` - 推荐歌曲
- `/fm/recommend` - FM推荐
- `/ai/recommend` - AI推荐

### 🎬 视频相关
- `/video/detail` - 视频详情
- `/video/url` - 视频播放地址

### 🎵 场景音乐
- `/scene/lists` - 场景列表
- `/scene/music` - 场景音乐
- `/scene/audio/list` - 场景音频列表
- `/scene/video/list` - 场景视频列表

### 🎨 主题音乐
- `/theme/music` - 主题音乐
- `/theme/music/detail` - 主题音乐详情
- `/theme/playlist` - 主题歌单
- `/theme/playlist/track` - 主题歌单曲目

### 📻 FM相关
- `/fm/class` - FM分类
- `/fm/songs` - FM歌曲
- `/personal/fm` - 私人FM

### 🎸 其他特色功能
- `/youth/channel/all` - 青春频道
- `/brush` - 刷刷功能
- `/ip` - IP相关

---

## 排行榜相关

### `/rank/list` - 排行榜列表

获取所有排行榜列表。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/rank/list?platform=kugou"
```

---

### `/rank/info` - 排行榜信息

获取指定排行榜的信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `rankid` - 排行榜ID

**请求示例：**
```bash
curl "http://localhost:3000/rank/info?rankid=123&platform=kugou"
```

---

### `/top/song` - 热门歌曲

获取热门歌曲排行。

**请求参数：**
- `platform` - 固定值 `kugou`
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/top/song?platform=kugou"
```

---

## 推荐相关

### `/everyday/recommend` - 每日推荐

获取每日推荐歌曲。

**请求参数：**
- `platform` - 固定值 `kugou`
- `token` - 用户token（可选）
- `userid` - 用户ID（可选）

**请求示例：**
```bash
curl "http://localhost:3000/everyday/recommend?platform=kugou"
```

---

### `/recommend/songs` - 推荐歌曲

获取推荐歌曲列表。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/recommend/songs?platform=kugou"
```

---

### `/ai/recommend` - AI推荐

获取AI智能推荐的歌曲。

**请求参数：**
- `platform` - 固定值 `kugou`
- `userid` - 用户ID（可选）
- `token` - 用户token（可选）

**请求示例：**
```bash
curl "http://localhost:3000/ai/recommend?platform=kugou"
```

---

## 视频相关

### `/video/detail` - 视频详情

获取视频的详细信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 视频hash

**请求示例：**
```bash
curl "http://localhost:3000/video/detail?hash=XXXXX&platform=kugou"
```

---

### `/video/url` - 视频播放地址

获取视频的播放URL。

**请求参数：**
- `platform` - 固定值 `kugou`
- `hash` - 视频hash
- `quality` - 视频质量（可选）

**请求示例：**
```bash
curl "http://localhost:3000/video/url?hash=XXXXX&platform=kugou"
```

---

## 场景音乐

### `/scene/lists` - 场景列表

获取所有场景分类列表。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/scene/lists?platform=kugou"
```

---

### `/scene/music` - 场景音乐

获取指定场景的音乐列表。

**请求参数：**
- `platform` - 固定值 `kugou`
- `sceneid` - 场景ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/scene/music?sceneid=123&platform=kugou"
```

---

## 主题音乐

### `/theme/music` - 主题音乐

获取主题音乐列表。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/theme/music?platform=kugou"
```

---

### `/theme/music/detail` - 主题音乐详情

获取主题音乐的详细信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `themeid` - 主题ID

**请求示例：**
```bash
curl "http://localhost:3000/theme/music/detail?themeid=123&platform=kugou"
```

---

## FM相关

### `/personal/fm` - 私人FM

获取个性化私人FM歌曲。

**请求参数：**
- `platform` - 固定值 `kugou`
- `token` - 用户token（可选）
- `userid` - 用户ID（可选）

**请求示例：**
```bash
curl "http://localhost:3000/personal/fm?platform=kugou"
```

---

### `/fm/class` - FM分类

获取FM的分类列表。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/fm/class?platform=kugou"
```

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 搜索相关](KuGou-API-Search)
- [酷狗音乐 API - 歌曲相关](KuGou-API-Song)
- [酷狗音乐 API - 歌单相关](KuGou-API-Playlist)
- [酷狗音乐 API - 用户相关](KuGou-API-User)

