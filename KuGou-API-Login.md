# 酷狗音乐 API - 登录相关

登录相关接口，包含手机号登录、二维码登录、微信登录、Token登录等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/login` | 普通登录 | ❌ |
| `/login/cellphone` | 手机号登录 | ❌ |
| `/login/qr/create` | 创建二维码登录 | ❌ |
| `/login/qr/check` | 检查二维码登录状态 | ❌ |
| `/login/qr/key` | 获取二维码key | ❌ |
| `/login/wx/create` | 创建微信登录 | ❌ |
| `/login/wx/check` | 检查微信登录状态 | ❌ |
| `/login/token` | Token登录 | ❌ |
| `/captcha/sent` | 发送验证码 | ❌ |

---

## `/login` - 普通登录

基本登录接口。

**请求参数：**
- `platform` - 固定值 `kugou`
- `username` - 用户名或手机号
- `password` - 密码

**请求示例：**
```bash
curl -X POST "http://localhost:3000/login?platform=kugou" \
  -d "username=手机号&password=密码"
```

**返回数据包含：**
- `token` - 用户token
- `userid` - 用户ID
- `dfid` - 设备ID

---

## `/login/cellphone` - 手机号登录

使用手机号和验证码登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `phone` - 手机号
- `captcha` - 验证码
- `countrycode` - 国家代码，默认86

**请求示例：**
```bash
curl -X POST "http://localhost:3000/login/cellphone?platform=kugou" \
  -d "phone=13800138000&captcha=123456"
```

---

## `/login/qr/create` - 创建二维码登录

创建二维码用于扫码登录。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/create?platform=kugou"
```

**返回数据包含：**
- `qrcode` - 二维码图片（base64或URL）
- `key` - 二维码唯一标识

---

## `/login/qr/check` - 检查二维码登录状态

检查二维码扫描和登录状态。

**请求参数：**
- `platform` - 固定值 `kugou`
- `key` - 二维码唯一标识

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/check?key=XXXXX&platform=kugou"
```

**返回状态：**
- 待扫描
- 已扫描待确认
- 登录成功（返回token等信息）
- 二维码已过期

---

## `/login/qr/key` - 获取二维码key

获取二维码的唯一标识key。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/login/qr/key?platform=kugou"
```

---

## `/login/wx/create` - 创建微信登录

创建微信登录会话。

**请求参数：**
- `platform` - 固定值 `kugou`

**请求示例：**
```bash
curl "http://localhost:3000/login/wx/create?platform=kugou"
```

**返回数据包含：**
- 微信登录URL或二维码
- 会话key

---

## `/login/wx/check` - 检查微信登录状态

检查微信登录的状态。

**请求参数：**
- `platform` - 固定值 `kugou`
- `key` - 会话key

**请求示例：**
```bash
curl "http://localhost:3000/login/wx/check?key=XXXXX&platform=kugou"
```

---

## `/login/token` - Token登录

使用token直接登录。

**请求参数：**
- `platform` - 固定值 `kugou`
- `token` - 用户token
- `userid` - 用户ID

**请求示例：**
```bash
curl "http://localhost:3000/login/token?token=xxx&userid=123456&platform=kugou"
```

---

## `/captcha/sent` - 发送验证码

发送手机验证码。

**请求参数：**
- `platform` - 固定值 `kugou`
- `phone` - 手机号
- `countrycode` - 国家代码，默认86

**请求示例：**
```bash
curl -X POST "http://localhost:3000/captcha/sent?platform=kugou" \
  -d "phone=13800138000"
```

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 用户相关](KuGou-API-User)
- [认证说明](Authentication)

