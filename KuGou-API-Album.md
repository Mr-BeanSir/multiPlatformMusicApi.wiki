# 酷狗音乐 API - 专辑相关

专辑相关接口，包含专辑详情、专辑歌曲、专辑商店等功能。

## 📑 接口列表

| 接口 | 说明 | 需要登录 |
|------|------|:-------:|
| `/album` | 获取专辑信息 | ❌ |
| `/album/detail` | 获取专辑详情 | ❌ |
| `/album/songs` | 获取专辑歌曲列表 | ❌ |
| `/album/shop` | 专辑商店 | ❌ |

---

## `/album` - 获取专辑信息

获取专辑的基本信息。

**请求参数：**
- `platform` - 固定值 `kugou`
- `albumid` - 专辑ID

**请求示例：**
```bash
curl "http://localhost:3000/album?albumid=12345&platform=kugou"
```

---

## `/album/detail` - 获取专辑详情

获取专辑的详细信息，包括专辑介绍、歌手信息等。

**请求参数：**
- `platform` - 固定值 `kugou`
- `albumid` - 专辑ID

**请求示例：**
```bash
curl "http://localhost:3000/album/detail?albumid=12345&platform=kugou"
```

**返回数据包含：**
- 专辑名称
- 专辑封面
- 发布时间
- 歌手信息
- 专辑描述
- 流派标签

---

## `/album/songs` - 获取专辑歌曲列表

获取专辑中的所有歌曲。

**请求参数：**
- `platform` - 固定值 `kugou`
- `albumid` - 专辑ID
- `page` - 页码，默认1
- `pagesize` - 每页数量，默认30

**请求示例：**
```bash
curl "http://localhost:3000/album/songs?albumid=12345&platform=kugou"
```

**返回数据包含：**
- 歌曲列表（包含hash、歌名、歌手等信息）
- 总数量
- 分页信息

---

## `/album/shop` - 专辑商店

获取专辑商店信息，包括专辑购买、销量等。

**请求参数：**
- `platform` - 固定值 `kugou`
- `albumid` - 专辑ID

**请求示例：**
```bash
curl "http://localhost:3000/album/shop?albumid=12345&platform=kugou"
```

**返回数据包含：**
- 价格信息
- 销量
- 购买链接

---

## 🔗 相关文档

- [酷狗音乐 API 概览](KuGou-API-Overview)
- [酷狗音乐 API - 搜索相关](KuGou-API-Search)
- [酷狗音乐 API - 歌曲相关](KuGou-API-Song)
- [酷狗音乐 API - 歌手相关](KuGou-API-Artist)

