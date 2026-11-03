# 认证说明

本文档介绍各个音乐平台的登录和认证方法。

## 认证方式

API 支持两种认证方式：

1. **Cookie 认证**（推荐） - 通过 HTTP Cookie 传递
2. **Query 参数认证** - 通过 URL 参数传递

## 网易云音乐认证

### 所需参数

- `MUSIC_U` - 用户凭证（必需）

### 获取方式

#### 方式一：手机号登录

```bash
POST http://localhost:3000/login/cellphone?platform=netease
```

**必选参数：**
- `phone` - 手机号码
- `password` - 密码（或 `md5_password`）

**可选参数：**
- `captcha` - 验证码
- `countrycode` - 国家码，默认 86

**示例：**

```bash
curl -X POST "http://localhost:3000/login/cellphone?phone=13800138000&password=yourpassword&platform=netease"
```

#### 方式二：二维码登录

**1. 生成二维码 key**

```bash
GET http://localhost:3000/login/qr/key?platform=netease
```

**2. 生成二维码**

```bash
GET http://localhost:3000/login/qr/create?key=YOUR_KEY&qrimg=true&platform=netease
```

`qrurl` 始终返回；添加 `qrimg=true` 后还会返回可直接展示的 Base64 二维码图片 `qrimg`。

**3. 轮询检查扫码状态**

```bash
GET http://localhost:3000/login/qr/check?key=YOUR_KEY&platform=netease
```

状态码说明：
- `800` - 二维码过期
- `801` - 等待扫码
- `802` - 待确认
- `803` - 登录成功

成功后返回的 Cookie 中包含 `MUSIC_U`。

### 使用认证

#### Cookie 方式（推荐）

```bash
curl -H "Cookie: MUSIC_U=your_music_u_value" \
  "http://localhost:3000/user/detail?uid=123456&platform=netease"
```

#### Query 参数方式

```bash
curl "http://localhost:3000/user/detail?uid=123456&MUSIC_U=your_music_u_value&platform=netease"
```

### 刷新登录

```bash
GET http://localhost:3000/login/refresh?platform=netease
```

建议每隔一段时间刷新一次登录状态。

### 检查登录状态

```bash
GET http://localhost:3000/login/status?platform=netease
```

## QQ音乐认证

### 所需参数

- `uin` - 用户ID（必需）
- `qm_keyst` - 登录凭证（必需）

### 获取方式

#### 二维码登录

**1. 获取二维码 key**

```bash
GET http://localhost:3000/login/qr/key?platform=qqmusic
```

此接口会直接返回二维码图片 `qrImg`（data URL），不需要额外调用 `/login/qr/create` 或添加 `qrimg=true`。

**2. 检查登录状态**

```bash
GET http://localhost:3000/login/qr/check?key=YOUR_KEY&platform=qqmusic
```

轮询此接口，直到返回登录成功。成功后会返回 `uin` 和 `qm_keyst`。

### 使用认证

#### Cookie 方式（推荐）

```bash
curl -H "Cookie: uin=your_uin; qm_keyst=your_keyst" \
  "http://localhost:3000/user/detail?platform=qqmusic"
```

#### Query 参数方式

```bash
curl "http://localhost:3000/user/detail?uin=your_uin&qm_keyst=your_keyst&platform=qqmusic"
```

### 刷新登录

```bash
GET http://localhost:3000/login/refresh?platform=qqmusic
```

Cookie 中需要包含 `uin` 和 `qm_keyst`。

## 酷狗音乐认证

### 所需参数

- `token` - 用户token（必需）
- `userid` - 用户ID（必需）
- `dfid` - 设备ID（可选但推荐）

### 获取方式

#### 方式一：手机号登录

```bash
POST http://localhost:3000/login/cellphone?platform=kugou
```

**必选参数：**
- `phone` - 手机号码
- `code` - 验证码

**发送验证码：**

```bash
GET http://localhost:3000/captcha/sent?phone=13800138000&platform=kugou
```

**登录示例：**

```bash
curl -X POST "http://localhost:3000/login/cellphone?phone=13800138000&code=123456&platform=kugou"
```

#### 方式二：二维码登录

**1. 获取二维码 key**

```bash
GET http://localhost:3000/login/qr/key?platform=kugou
```

**2. 创建二维码**

```bash
GET http://localhost:3000/login/qr/create?key=YOUR_KEY&platform=kugou
```

**3. 轮询检查扫码状态**

```bash
GET http://localhost:3000/login/qr/check?key=YOUR_KEY&platform=kugou
```

#### 方式三：微信登录

**1. 创建微信登录**

```bash
GET http://localhost:3000/login/wx/create?platform=kugou
```

**2. 检查登录状态**

```bash
GET http://localhost:3000/login/wx/check?key=YOUR_KEY&platform=kugou
```

### 获取设备ID

```bash
GET http://localhost:3000/register/dev?platform=kugou
```

返回的 `dfid` 用于某些需要设备标识的接口。

### 使用认证

#### Cookie 方式（推荐）

```bash
curl -H "Cookie: token=your_token; userid=your_userid; dfid=your_dfid" \
  "http://localhost:3000/user/detail?platform=kugou"
```

#### Query 参数方式

```bash
curl "http://localhost:3000/user/detail?token=your_token&userid=your_userid&dfid=your_dfid&platform=kugou"
```

## 需要登录的接口

以下接口需要登录后才能使用：

### 用户相关
- `/user/detail` - 获取用户详情（部分平台）
- `/user/playlist` - 获取用户歌单
- `/user/record` - 获取播放记录
- `/user/follows` - 获取关注列表
- `/user/followeds` - 获取粉丝列表

### 歌单相关
- `/playlist/create` - 创建歌单
- `/playlist/delete` - 删除歌单
- `/playlist/update` - 更新歌单
- `/playlist/tracks` - 添加/删除歌曲
- `/playlist/subscribe` - 收藏/取消收藏歌单

### 收藏相关
- `/like` - 喜欢音乐
- `/album/sub` - 收藏/取消收藏专辑
- `/artist/sub` - 收藏/取消收藏歌手
- `/mv/sub` - 收藏/取消收藏MV

### 推荐相关
- `/recommend/songs` - 每日推荐歌曲
- `/recommend/resource` - 每日推荐歌单
- `/personal/fm` - 私人FM（部分平台）

### 云盘相关（仅网易云）
- `/cloud` - 云盘数据
- `/user/cloud` - 用户云盘

## 注意事项

### 1. Cookie 过期

登录凭证会过期，建议：

- 定期调用刷新接口
- 捕获 401 错误并重新登录
- 使用前先检查登录状态

### 2. 安全性

- **不要**在客户端直接暴露 Cookie
- **不要**在公共代码仓库中提交认证信息
- 建议使用环境变量或配置文件存储

### 3. 跨域请求

浏览器环境下使用 Cookie 认证需要：

```javascript
fetch('http://localhost:3000/user/detail?platform=netease', {
  credentials: 'include'  // 发送 Cookie
})
```

### 4. 多账号管理

如需支持多账号，建议：

- 为每个账号维护独立的 Cookie
- 在请求时动态设置认证参数

## 完整登录示例

### JavaScript 示例

```javascript
// 网易云音乐二维码登录
async function neteaseQRLogin() {
  // 1. 获取 key
  const keyRes = await fetch('http://localhost:3000/login/qr/key?platform=netease')
  const { data: { unikey } } = await keyRes.json()
  
  // 2. 生成二维码
  const qrRes = await fetch(`http://localhost:3000/login/qr/create?key=${unikey}&platform=netease`)
  const { data: { qrimg } } = await qrRes.json()
  
  // 显示二维码
  showQRCode(qrimg)
  
  // 3. 轮询检查状态
  const checkStatus = setInterval(async () => {
    const checkRes = await fetch(`http://localhost:3000/login/qr/check?key=${unikey}&platform=netease`)
    const { code, cookie } = await checkRes.json()
    
    if (code === 803) {
      // 登录成功
      clearInterval(checkStatus)
      saveCookie(cookie)  // 保存 Cookie
      console.log('登录成功')
    } else if (code === 800) {
      // 二维码过期
      clearInterval(checkStatus)
      console.log('二维码已过期')
    }
  }, 3000)
}

// 使用认证信息请求
async function getUserPlaylist(uid, cookie) {
  const res = await fetch(
    `http://localhost:3000/user/playlist?uid=${uid}&platform=netease`,
    {
      headers: {
        'Cookie': cookie
      }
    }
  )
  return await res.json()
}
```

### Python 示例

```python
import requests
import time

# 网易云音乐二维码登录
def netease_qr_login():
    base_url = "http://localhost:3000"
    
    # 1. 获取 key
    key_res = requests.get(f"{base_url}/login/qr/key?platform=netease")
    unikey = key_res.json()['data']['unikey']
    
    # 2. 生成二维码
    qr_res = requests.get(f"{base_url}/login/qr/create?key={unikey}&platform=netease")
    qrimg = qr_res.json()['data']['qrimg']
    
    print(f"请扫描二维码: {qrimg}")
    
    # 3. 轮询检查状态
    while True:
        check_res = requests.get(f"{base_url}/login/qr/check?key={unikey}&platform=netease")
        data = check_res.json()
        
        if data['code'] == 803:
            # 登录成功
            cookie = data['cookie']
            print("登录成功")
            return cookie
        elif data['code'] == 800:
            print("二维码已过期")
            return None
        
        time.sleep(3)

# 使用认证信息请求
def get_user_playlist(uid, cookie):
    res = requests.get(
        f"http://localhost:3000/user/playlist?uid={uid}&platform=netease",
        headers={"Cookie": cookie}
    )
    return res.json()

# 使用示例
cookie = netease_qr_login()
if cookie:
    playlist = get_user_playlist("123456", cookie)
    print(playlist)
```

## 常见问题

### Q: Cookie 如何提取？

A: 登录成功后，从响应的 `cookie` 字段或 `Set-Cookie` 头中提取。

### Q: 为什么有些接口不需要登录也能用？

A: 公开接口（如搜索、榜单等）不需要登录，但用户相关的数据需要登录。

### Q: Cookie 有效期多长？

A: 不同平台不同，一般为数天到数月，建议定期刷新。

### Q: 可以同时使用多个平台的认证吗？

A: 可以，只需在请求时传递对应平台的认证参数即可。

## 相关文档

- [快速开始](Quick-Start)
- [API 概览](API-Overview)
- [网易云音乐 API](Netease-API)
- [QQ音乐 API](QQMusic-API)
- [酷狗音乐 API](KuGou-API)

