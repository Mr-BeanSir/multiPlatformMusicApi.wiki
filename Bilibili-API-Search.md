# Bilibili 搜索 API

## 目录

- [综合搜索](#综合搜索)
- [搜索建议](#搜索建议)

---

## 搜索建议

根据输入的关键词获取搜索建议列表，用于搜索框的自动补全功能。

### 接口地址

```
GET /search/suggest
```

### 请求参数

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `platform` | string | 是 | - | 必须为 `bilibili` |
| `keyword` | string | 是 | - | 搜索关键词（1-50字符） |
| `highlight` | number | 否 | 0 | 是否返回高亮标签（0:不高亮, 1:高亮） |

### 响应数据

```json
{
  "code": 200,
  "success": true,
  "data": {
    "keyword": "音乐",
    "total": 10,
    "suggestions": [
      {
        "value": "音乐推荐",
        "term": "音乐推荐",
        "name": "音乐推荐",
        "name_raw": "<em class=\"suggest_high_light\">音乐</em>推荐",
        "type": "tag",
        "ref": 0
      }
    ]
  }
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `keyword` | string | 输入的搜索关键词 |
| `total` | number | 建议总数 |
| `suggestions` | array | 搜索建议列表 |

#### 建议项字段 (suggestions)

| 字段 | 类型 | 说明 |
|------|------|------|
| `value` | string | 建议值（用于发起搜索） |
| `term` | string | 原始搜索词 |
| `name` | string | 显示名称（纯文本，已清理HTML标签） |
| `name_raw` | string | 原始名称（包含高亮标签） |
| `type` | string | 类型标识 |
| `ref` | number | 引用计数 |

### 请求示例

#### 基础使用

```bash
# cURL
curl "http://localhost:3000/search/suggest?keyword=音乐&platform=bilibili"

# JavaScript (fetch)
fetch('http://localhost:3000/search/suggest?keyword=音乐&platform=bilibili')
  .then(res => res.json())
  .then(data => {
    console.log('搜索建议:', data.data.suggestions)
  })
```

#### 使用 Axios

```javascript
const axios = require('axios')

async function getSearchSuggestions(keyword) {
  try {
    const response = await axios.get('http://localhost:3000/search/suggest', {
      params: {
        keyword: keyword,
        platform: 'bilibili'
      }
    })
    return response.data.data.suggestions
  } catch (error) {
    console.error('获取搜索建议失败:', error.message)
  }
}

// 使用
const suggestions = await getSearchSuggestions('音乐')
suggestions.forEach(item => {
  console.log(`- ${item.name} (${item.value})`)
})
```

#### 实现搜索自动补全

```javascript
// 实时搜索建议（带防抖）
let debounceTimer = null

function onSearchInput(keyword) {
  clearTimeout(debounceTimer)
  
  if (!keyword || keyword.length < 1) {
    clearSuggestions()
    return
  }
  
  debounceTimer = setTimeout(async () => {
    try {
      const response = await fetch(
        `http://localhost:3000/search/suggest?keyword=${encodeURIComponent(keyword)}&platform=bilibili`
      )
      const result = await response.json()
      
      if (result.success) {
        displaySuggestions(result.data.suggestions)
      }
    } catch (error) {
      console.error('获取建议失败:', error)
    }
  }, 300) // 300ms 防抖
}

function displaySuggestions(suggestions) {
  const container = document.getElementById('suggestions')
  container.innerHTML = suggestions.map(item => 
    `<div class="suggestion-item" onclick="selectSuggestion('${item.value}')">
      ${item.name}
    </div>`
  ).join('')
}

function selectSuggestion(value) {
  document.getElementById('search-input').value = value
  // 执行搜索
  performSearch(value)
}
```

### 错误码

| 错误码 | 说明 |
|--------|------|
| 400 | 参数错误（关键词为空或过长） |
| 500 | 服务器错误 |

### 使用技巧

#### 1. 防抖优化

搜索建议通常会在用户输入时实时调用，建议添加防抖处理，避免频繁请求：

```javascript
// 防抖函数
function debounce(func, delay) {
  let timer = null
  return function(...args) {
    clearTimeout(timer)
    timer = setTimeout(() => func.apply(this, args), delay)
  }
}

// 使用
const getSuggestions = debounce(async (keyword) => {
  const response = await fetch(
    `http://localhost:3000/search/suggest?keyword=${keyword}&platform=bilibili`
  )
  const data = await response.json()
  return data
}, 300)
```

#### 2. 缓存优化

本接口已启用 5 分钟缓存，相同关键词在短时间内会直接返回缓存结果，无需担心频繁请求。

#### 3. 空结果处理

```javascript
async function getSearchSuggestions(keyword) {
  const response = await fetch(
    `http://localhost:3000/search/suggest?keyword=${keyword}&platform=bilibili`
  )
  const result = await response.json()
  
  if (result.success && result.data.suggestions.length === 0) {
    console.log('没有找到相关建议')
    return []
  }
  
  return result.data.suggestions
}
```

### 常见问题

#### Q: 搜索建议最多返回多少条？

A: Bilibili API 通常返回 10 条搜索建议。

#### Q: 如何处理 HTML 高亮标签？

A: 接口已自动清理 HTML 标签，使用 `name` 字段获取纯文本。如需高亮显示，可使用 `name_raw` 字段，或自行实现高亮逻辑。

#### Q: 搜索建议支持哪些语言？

A: 支持中文、英文等多种语言的关键词。

#### Q: 最短输入多少字符才会有建议？

A: 建议至少输入 1 个字符，但实际使用中建议 2-3 个字符以获得更准确的结果。

---

## 综合搜索

搜索 Bilibili 平台的视频、番剧、用户等内容。

**注意**: 
- 响应格式与 Netease 平台保持一致，便于跨平台使用
- 使用 Bilibili WBI 接口 `/x/web-interface/wbi/search/type`
- `page_size` 默认值为 20

### 接口地址

```
GET /search
```

### 请求参数

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `platform` | string | 是 | - | 必须为 `bilibili` |
| `keyword` | string | 是* | - | 搜索关键词（1-100字符） |
| `keywords` | string | 否 | - | 兼容参数，与 keyword 二选一 |
| `search_type` | string | 否 | `video` | 搜索类型，见下表 |
| `type` | string | 否 | - | 兼容参数，可用于跨平台 |
| `page` | number | 否 | 1 | 页码 |
| `page_size` | number | 否 | 20 | 每页数量（默认20） |
| `limit` | number | 否 | 20 | 兼容参数，同 page_size（默认20） |
| `offset` | number | 否 | - | 兼容参数，偏移量（会转换为页码） |
| `order` | string | 否 | `totalrank` | 排序方式（仅视频搜索），见下表 |
| `duration` | number | 否 | 0 | 时长筛选（仅视频搜索） |
| `tids` | number | 否 | 0 | 分区筛选（仅视频搜索） |

> *`keyword` 和 `keywords` 参数二选一必填

#### 搜索类型 (search_type)

| 值 | 说明 | type 参数 |
|----|------|-----------|
| `video` | 视频 | 1014 |
| `bili_user` 或 `user` | 用户 | 1002 |
| `article` | 专栏 | - |
| `live_room` 或 `live` | 直播 | - |
| `media_bangumi` 或 `bangumi` | 番剧/影视 | - |

#### 排序方式 (order)

| 值 | 说明 |
|----|------|
| `totalrank` | 综合排序（默认） |
| `click` | 最多点击 |
| `pubdate` | 最新发布 |
| `dm` | 最多弹幕 |
| `stow` | 最多收藏 |

#### 时长筛选 (duration)

| 值 | 说明 |
|----|------|
| 0 | 全部时长（默认） |
| 1 | 0-10分钟 |
| 2 | 10-30分钟 |
| 3 | 30-60分钟 |
| 4 | 60分钟以上 |

#### 分区筛选 (tids)

使用分区ID进行筛选，详见 [Bilibili API 概览](./Bilibili-API-Overview.md) 中的分区说明。

### 响应数据

**视频搜索** (`search_type=video`):

```json
{
  "code": 200,
  "success": true,
  "data": {
    "result": {
      "videos": [
        {
          "id": "BV1xx411c7mD",
          "bvid": "BV1xx411c7mD",
          "aid": 12345678,
          "title": "视频标题（已清理HTML标签）",
          "description": "视频简介...",
          "pic": "https://i0.hdslb.com/bfs/archive/...",
          "author": "UP主昵称",
          "mid": 123456,
          "play": 100000,
          "videoReview": 500,
          "favorites": 2000,
          "duration": 205,
          "pubdate": 1609459200,
          "tag": "标签1,标签2",
          "type": "音乐·综合",
          "typeId": "3",
          "platform": "bilibili"
        }
      ],
      "videoCount": 1000,
      "hasMore": true
    }
  }
}
```

**用户搜索** (`search_type=bili_user`):

```json
{
  "code": 200,
  "success": true,
  "data": {
    "result": {
      "users": [
        {
          "userId": 123456,
          "mid": 123456,
          "nickname": "用户昵称",
          "avatarUrl": "https://...",
          "signature": "个性签名",
          "gender": 0,
          "level": 6,
          "fans": 10000,
          "videos": 100,
          "officialVerify": {
            "type": 0,
            "desc": "认证信息"
          },
          "vipType": 2,
          "platform": "bilibili"
        }
      ],
      "userCount": 62,
      "hasMore": false
    }
  }
}
```

### 字段说明

#### 通用字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `result` | object | 搜索结果对象（与 Netease 格式一致） |
| `hasMore` | boolean | 是否有更多结果 |

#### 视频结果字段 (videos)

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 视频ID（BV号） |
| `bvid` | string | 视频BV号 |
| `aid` | number | 视频AV号 |
| `title` | string | 视频标题（已清理HTML标签） |
| `description` | string | 视频简介 |
| `pic` | string | 封面图URL（完整路径） |
| `author` | string | UP主昵称 |
| `mid` | number | UP主UID |
| `play` | number | 播放量 |
| `videoReview` | number | 弹幕数 |
| `favorites` | number | 收藏数 |
| `duration` | number | 时长（秒） |
| `pubdate` | number | 发布时间（Unix时间戳） |
| `tag` | string | 标签（逗号分隔） |
| `type` | string | 分区名称 |
| `typeId` | string | 分区ID |
| `platform` | string | 平台标识（固定为 bilibili） |

#### 用户结果字段 (users)

| 字段 | 类型 | 说明 |
|------|------|------|
| `userId` | number | 用户ID |
| `mid` | number | 用户UID（同 userId） |
| `nickname` | string | 昵称 |
| `avatarUrl` | string | 头像URL |
| `signature` | string | 个性签名 |
| `gender` | number | 性别 |
| `level` | number | 等级 |
| `fans` | number | 粉丝数 |
| `videos` | number | 投稿数 |
| `officialVerify` | object | 认证信息 |
| `vipType` | number | 大会员类型 |
| `platform` | string | 平台标识 |

### 请求示例

#### 基础搜索（视频）

```bash
# cURL
curl "http://localhost:3000/search?keyword=音乐&platform=bilibili"

# 兼容 Netease 格式
curl "http://localhost:3000/search?keywords=音乐&type=1014&platform=bilibili"

# JavaScript
fetch('http://localhost:3000/search?keyword=音乐&platform=bilibili')
  .then(res => res.json())
  .then(data => {
    const videos = data.data.result.videos
    console.log(`找到 ${videos.length} 个视频`)
  })
```

#### 搜索用户

```bash
# 使用 bili_user 类型
curl "http://localhost:3000/search?keyword=音乐&search_type=bili_user&platform=bilibili"

# 兼容 Netease 格式（type=1002）
curl "http://localhost:3000/search?keywords=音乐&type=1002&platform=bilibili"
```

#### 高级搜索（带筛选）

```bash
# 搜索音乐区10-30分钟的视频，按最新发布排序
curl "http://localhost:3000/search?keyword=钢琴&search_type=video&tids=3&duration=2&order=pubdate&platform=bilibili"

# JavaScript
const axios = require('axios')
const response = await axios.get('http://localhost:3000/search', {
  params: {
    keyword: '钢琴',
    search_type: 'video',
    tids: 3,           // 音乐区
    duration: 2,       // 10-30分钟
    order: 'pubdate',  // 最新发布
    page: 1,
    page_size: 30,
    platform: 'bilibili'
  }
})
console.log(response.data)
```

#### 搜索用户

```bash
curl "http://localhost:3000/search?keyword=音乐人&search_type=user&platform=bilibili"
```

#### 分页搜索

```bash
# 获取第2页，每页50条
curl "http://localhost:3000/search?keyword=古典音乐&page=2&page_size=50&platform=bilibili"
```

### 错误码

| 错误码 | 说明 |
|--------|------|
| 400 | 参数错误（关键词为空或过长） |
| 500 | 服务器错误 |

### 使用技巧

#### 1. 搜索音乐相关内容

```javascript
// 搜索音乐区视频
const searchMusic = async (keyword) => {
  const response = await fetch(
    `http://localhost:3000/search?keyword=${keyword}&tids=3&platform=bilibili`
  )
  return response.json()
}
```

#### 2. 搜索高质量长视频

```javascript
// 搜索60分钟以上，按收藏数排序
const searchLongVideos = async (keyword) => {
  const response = await fetch(
    `http://localhost:3000/search?keyword=${keyword}&duration=4&order=stow&platform=bilibili`
  )
  return response.json()
}
```

#### 3. 搜索最新发布内容

```javascript
// 按发布时间排序
const searchLatest = async (keyword) => {
  const response = await fetch(
    `http://localhost:3000/search?keyword=${keyword}&order=pubdate&platform=bilibili`
  )
  return response.json()
}
```

### 常见问题

#### Q: 为什么搜索结果总数显示很大，但实际只能翻到前几十页？

A: 这是 Bilibili 的限制，搜索结果通常只能访问前1000-2000条。

#### Q: 如何提高搜索准确度？

A: 可以组合使用分区筛选 (`tids`) 和排序方式 (`order`)，或者使用更精确的关键词。

#### Q: 搜索结果中的标题为什么包含HTML标签？

A: Bilibili API 会用 `<em>` 标签标记匹配的关键词，用于高亮显示。如需纯文本，请自行清理。

## 相关接口

- [视频信息](./Bilibili-API-Video.md)
- [用户信息](./Bilibili-API-User.md)

