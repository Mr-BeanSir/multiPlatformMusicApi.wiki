# Bilibili API 概览

## 简介

Bilibili 平台适配器提供了对 Bilibili 视频、用户等功能的 API 访问。虽然 Bilibili 主要是视频平台，但其音频相关内容（音乐区、音频专栏等）也可以通过本接口进行访问。

## 平台信息

- **平台标识**: `bilibili`
- **API域名**: `https://api.bilibili.com`
- **官网**: `https://www.bilibili.com`
- **默认缓存时间**: 10分钟

## 通用参数

所有 Bilibili API 请求都需要包含以下参数：

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `platform` | string | 是 | 必须为 `bilibili` |

## 认证参数

某些需要用户身份的接口需要提供以下认证参数：

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `SESSDATA` | string | 否 | Bilibili 用户认证 Cookie |
| `cookie` | string | 否 | 完整的 Cookie 字符串 |

## 响应格式

### 成功响应

```json
{
  "code": 200,
  "success": true,
  "data": {
    // 具体数据
  }
}
```

### 错误响应

```json
{
  "code": 500,
  "success": false,
  "message": "错误信息",
  "error": "详细错误描述"
}
```

## 功能模块

### 搜索相关

- [搜索建议](./Bilibili-API-Search.md#搜索建议) - 获取搜索关键词建议（自动补全）
- [综合搜索](./Bilibili-API-Search.md#综合搜索) - 搜索视频、用户等内容

### 视频相关

- [播放地址获取](./Bilibili-API-Playurl.md) - 获取视频/音频播放流地址

## 快速开始

### 搜索建议（自动补全）

```bash
GET /search/suggest?keyword=音乐&platform=bilibili
```

### 搜索视频

```bash
GET /search?keyword=音乐&platform=bilibili
```

### 获取播放地址

```bash
GET /video/playurl?bvid=BV1xx411c7mD&cid=123456&platform=bilibili
```

## 分区说明

Bilibili 分区 ID 对照表：

| 分区名称 | 分区ID | 说明 |
|---------|--------|------|
| 音乐 | 3 | 音乐区 |
| 舞蹈 | 129 | 舞蹈区 |
| 游戏 | 4 | 游戏区 |
| 知识 | 36 | 知识区 |
| 科技 | 188 | 科技区 |
| 运动 | 234 | 运动区 |
| 汽车 | 223 | 汽车区 |
| 生活 | 160 | 生活区 |
| 美食 | 211 | 美食区 |
| 动物圈 | 217 | 动物圈 |
| 鬼畜 | 119 | 鬼畜区 |
| 时尚 | 155 | 时尚区 |
| 资讯 | 202 | 资讯区 |
| 娱乐 | 5 | 娱乐区 |
| 影视 | 181 | 影视区 |
| 纪录片 | 177 | 纪录片 |

## 注意事项

1. **API频率限制**: Bilibili 对 API 调用有频率限制，建议合理使用缓存
2. **Cookie 时效**: 认证 Cookie (SESSDATA) 有效期约为一个月，需要定期更新
3. **区域限制**: 部分内容可能受地区限制
4. **视频编号**: Bilibili 同时支持 AV号和BV号，建议优先使用 BV号
5. **接口稳定性**: Bilibili API 可能会变动，请注意版本更新

## 开发资源

- [Bilibili API 收集项目](https://github.com/SocialSisterYi/bilibili-API-collect)
- [Bilibili 开放平台](https://openhome.bilibili.com/)

## 更新日志

### v1.1.0 (当前版本)

- ✅ 搜索建议（自动补全）
- ✅ 综合搜索（与 Netease 格式兼容）
- ✅ 播放地址获取（支持音频/视频流）
- ✅ 备用地址列表
- ✅ 多音质支持

### 开发中

- 🚧 视频信息查询
- 🚧 用户信息查询
- 🚧 评论获取
- 🚧 弹幕获取

