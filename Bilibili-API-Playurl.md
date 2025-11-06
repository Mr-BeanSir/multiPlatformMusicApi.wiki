# Bilibili 播放地址 API

## 获取播放地址

获取 Bilibili 视频的播放流地址，包括音频流和视频流。

**注意**: 本接口主要返回音频流地址，适用于音乐播放场景。

### 接口地址

```
GET /video/playurl
```

### 请求参数

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `platform` | string | 是 | - | 必须为 `bilibili` |
| `bvid` | string | 是 | - | 视频BV号 |
| `cid` | number | 是 | - | 视频CID（可从视频信息接口获取） |
| `fnval` | number | 否 | 4048 | 流格式标识 |
| `qn` | number | 否 | 80 | 清晰度（80=1080P, 64=720P, 32=480P, 16=360P） |
| `from_client` | string | 否 | BROWSER | 客户端类型 |
| `is_main_page` | boolean | 否 | true | 是否主页面 |

### 响应数据

```json
{
  "code": 200,
  "success": true,
  "data": {
    "bvid": "BV1P516BNEfs",
    "cid": 33676462771,
    "quality": 64,
    "format": "flv720",
    "timelength": 2793433,
    "duration": 2793,
    "accept_quality": [80, 64, 32, 16],
    "accept_description": [
      "高清 1080P",
      "高清 720P",
      "清晰 480P",
      "流畅 360P"
    ],
    "support_formats": [
      {
        "quality": 80,
        "format": "flv",
        "new_description": "1080P 高清",
        "display_desc": "1080P",
        "codecs": ["av01.0.00M.10.0.110.01.01.01.0", "avc1.640033"]
      }
    ],
    "dash": {
      "duration": 2794,
      "minBufferTime": 1.5
    },
    "audio": [
      {
        "id": 30232,
        "baseUrl": "https://xy220x180x77x18xy.mcdn.bilivideo.cn:8082/v1/resource/...",
        "backupUrl": [
          "https://cn-gddg-ct-01-11.bilivideo.com/...",
          "https://upos-sz-mirror08c.bilivideo.com/..."
        ],
        "bandwidth": 97651,
        "mimeType": "audio/mp4",
        "codecs": "mp4a.40.2",
        "width": 0,
        "height": 0,
        "frameRate": "",
        "sar": "",
        "startWithSap": 0,
        "codecid": 0,
        "segment": {
          "initialization": "0-817",
          "indexRange": "818-7557"
        }
      },
      {
        "id": 30280,
        "baseUrl": "https://xy183x94x183x135xy.mcdn.bilivideo.cn:8082/...",
        "backupUrl": ["https://..."],
        "bandwidth": 97651,
        "mimeType": "audio/mp4",
        "codecs": "mp4a.40.2"
      }
    ],
    "video": [],
    "platform": "bilibili"
  }
}
```

### 字段说明

#### 基础信息

| 字段 | 类型 | 说明 |
|------|------|------|
| `bvid` | string | 视频BV号 |
| `cid` | number | 视频CID |
| `quality` | number | 当前清晰度 |
| `format` | string | 视频格式 |
| `timelength` | number | 视频总时长（毫秒） |
| `duration` | number | 视频总时长（秒） |
| `accept_quality` | array | 支持的清晰度列表 |
| `accept_description` | array | 清晰度描述列表 |
| `support_formats` | array | 支持的格式列表 |
| `platform` | string | 平台标识（bilibili） |

#### 音频流信息 (audio)

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | number | 音频ID |
| `baseUrl` | string | 主播放地址 |
| `backupUrl` | array | 备用播放地址列表 |
| `bandwidth` | number | 带宽（bps） |
| `mimeType` | string | MIME类型 |
| `codecs` | string | 编码格式 |
| `segment` | object | 分段信息 |

### 请求示例

#### 基础使用

```bash
# cURL
curl "http://localhost:3000/video/playurl?bvid=BV1P516BNEfs&cid=33676462771&platform=bilibili"

# 指定清晰度（720P）
curl "http://localhost:3000/video/playurl?bvid=BV1P516BNEfs&cid=33676462771&qn=64&platform=bilibili"
```

#### JavaScript (fetch)

```javascript
async function getPlayUrl(bvid, cid, quality = 80) {
  const response = await fetch(
    `http://localhost:3000/video/playurl?bvid=${bvid}&cid=${cid}&qn=${quality}&platform=bilibili`
  )
  const result = await response.json()
  
  if (result.success && result.data.audio.length > 0) {
    // 返回第一个音频流
    const audio = result.data.audio[0]
    console.log('主播放地址:', audio.baseUrl)
    console.log('备用地址数量:', audio.backupUrl.length)
    console.log('比特率:', Math.floor(audio.bandwidth / 1000), 'kbps')
    
    return audio
  }
  
  throw new Error('无可用音频流')
}

// 使用
const audio = await getPlayUrl('BV1P516BNEfs', 33676462771)
```

#### 使用 Axios

```javascript
const axios = require('axios')

async function getPlayUrlWithRetry(bvid, cid) {
  try {
    const response = await axios.get('http://localhost:3000/video/playurl', {
      params: {
        bvid: bvid,
        cid: cid,
        platform: 'bilibili'
      }
    })
    
    const audio = response.data.data.audio
    
    if (!audio || audio.length === 0) {
      throw new Error('无可用音频流')
    }
    
    // 返回所有音频流（包含多个音质）
    return audio.map(item => ({
      url: item.baseUrl,
      backups: item.backupUrl,
      quality: item.id,
      bitrate: item.bandwidth,
      format: item.mimeType,
      codecs: item.codecs
    }))
  } catch (error) {
    console.error('获取播放地址失败:', error.message)
    throw error
  }
}

// 使用
const audioStreams = await getPlayUrlWithRetry('BV1P516BNEfs', 33676462771)
console.log(`找到 ${audioStreams.length} 个音频流`)
```

### 完整流程示例

#### 从搜索到播放

```javascript
const axios = require('axios')

async function searchAndPlay(keyword) {
  // 1. 搜索视频
  console.log('🔍 搜索:', keyword)
  const searchRes = await axios.get('http://localhost:3000/search', {
    params: {
      keyword: keyword,
      platform: 'bilibili'
    }
  })
  
  const videos = searchRes.data.data.result.videos
  if (videos.length === 0) {
    throw new Error('未找到视频')
  }
  
  const video = videos[0]
  console.log('📺 找到:', video.title)
  
  // 2. 获取视频详情（获取CID）
  const infoRes = await axios.get('http://localhost:3000/video/info', {
    params: {
      bvid: video.bvid,
      platform: 'bilibili'
    }
  })
  
  const videoInfo = infoRes.data.data
  const cid = videoInfo.pages[0].cid
  console.log('📝 CID:', cid)
  
  // 3. 获取播放地址
  const playRes = await axios.get('http://localhost:3000/video/playurl', {
    params: {
      bvid: video.bvid,
      cid: cid,
      platform: 'bilibili'
    }
  })
  
  const playData = playRes.data.data
  const audio = playData.audio[0]
  
  console.log('🎵 播放地址获取成功!')
  console.log('主地址:', audio.baseUrl)
  console.log('时长:', Math.floor(playData.duration / 60), '分', playData.duration % 60, '秒')
  console.log('比特率:', Math.floor(audio.bandwidth / 1000), 'kbps')
  
  return {
    title: videoInfo.title,
    author: videoInfo.owner.name,
    duration: playData.duration,
    audioUrl: audio.baseUrl,
    backupUrls: audio.backupUrl
  }
}

// 使用
searchAndPlay('音乐').then(result => {
  console.log('\n✅ 可以开始播放了!')
  console.log('标题:', result.title)
  console.log('UP主:', result.author)
})
```

### 错误码

| 错误码 | 说明 |
|--------|------|
| 400 | 参数错误（缺少 bvid 或 cid） |
| 403 | 无权限访问（可能需要登录） |
| 404 | 视频不存在 |
| 500 | 服务器错误 |

### 使用技巧

#### 1. 选择最佳音质

```javascript
function selectBestAudio(audioList) {
  if (!audioList || audioList.length === 0) {
    return null
  }
  
  // 按比特率排序，选择最高音质
  const sorted = audioList.sort((a, b) => b.bandwidth - a.bandwidth)
  return sorted[0]
}

const playData = await getPlayUrl('BV1xx', 123456)
const bestAudio = selectBestAudio(playData.audio)
console.log('最佳音质:', Math.floor(bestAudio.bandwidth / 1000), 'kbps')
```

#### 2. 备用地址容错

```javascript
async function playWithFallback(audio) {
  const urls = [audio.baseUrl, ...audio.backupUrl]
  
  for (const url of urls) {
    try {
      // 尝试播放
      await tryPlayAudio(url)
      console.log('播放成功:', url.substring(0, 30))
      return true
    } catch (error) {
      console.warn('播放失败，尝试备用地址...')
      continue
    }
  }
  
  throw new Error('所有播放地址均失败')
}
```

#### 3. 多P视频处理

```javascript
async function getMultiPartPlayUrls(bvid) {
  // 1. 获取视频信息
  const infoRes = await axios.get('http://localhost:3000/video/info', {
    params: { bvid, platform: 'bilibili' }
  })
  
  const pages = infoRes.data.data.pages
  console.log(`视频共 ${pages.length} P`)
  
  // 2. 获取每一P的播放地址
  const playUrls = []
  for (const page of pages) {
    const playRes = await axios.get('http://localhost:3000/video/playurl', {
      params: {
        bvid: bvid,
        cid: page.cid,
        platform: 'bilibili'
      }
    })
    
    playUrls.push({
      part: page.page,
      title: page.part,
      duration: page.duration,
      audio: playRes.data.data.audio[0]
    })
  }
  
  return playUrls
}
```

### 常见问题

#### Q: 如何获取CID？

A: CID需要先调用 `/video/info` 接口获取视频信息，从 `pages` 数组中获取。每个分P都有独立的CID。

```javascript
const videoInfo = await getVideoInfo(bvid)
const cid = videoInfo.pages[0].cid  // 第一P的CID
```

#### Q: 播放地址有有效期吗？

A: 是的，播放地址包含签名和过期时间，通常有效期为几小时。建议不要长时间缓存播放地址。

#### Q: 如何选择不同清晰度？

A: 通过 `qn` 参数指定：80=1080P, 64=720P, 32=480P, 16=360P。但最终返回的清晰度取决于视频支持的格式。

#### Q: 为什么 video 数组为空？

A: 本接口主要用于音频播放场景，因此重点返回 `audio` 数据。如需视频流，请参考完整的 DASH 数据结构。

#### Q: 如何处理多个音频流？

A: 响应中可能包含多个不同码率的音频流，可以根据 `bandwidth` 选择合适的音质，或让用户手动选择。

### 注意事项

1. **地址有效期**: 播放地址会过期，建议缓存时间不超过 10 分钟
2. **备用地址**: 主地址失败时应尝试备用地址
3. **权限限制**: 某些视频可能需要大会员权限
4. **地区限制**: 部分视频有地区限制
5. **流量消耗**: 音频文件可能较大，注意流量消耗

## 相关接口

- [视频搜索](./Bilibili-API-Search.md) - 搜索视频
- [综合搜索](./Bilibili-API-Search.md#综合搜索) - 搜索视频、用户等

