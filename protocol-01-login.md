# 闲鱼登录协议

> 合规提示：本文档仅用于理解本人账号的登录流程。请勿批量注册、养号或使用他人账号登录。

## 1. 扫码登录流程（5 步）

### 1.1 获取 `_m_h5_tk`

```
GET https://h5api.m.goofish.com/h5/mtop.gaia.nodejs.gaia.idle.data.gw.v2.index.get/1.0/
  不带 Cookie
```

从响应的 `Set-Cookie` 中提取：
- `_m_h5_tk` — 签名种子（格式 `{token}_{timestamp}`）
- `_m_h5_tk_enc` — 加密令牌

### 1.2 获取登录参数

```
GET https://passport.goofish.com/mini_login.htm?
  lang=zh_cn
  &appName=xianyu
  &appEntrance=web
  &styleType=vertical
  &bizParams=
  &notLoadSsoView=false
  &notKeepLogin=false
  &isMobile=false
  &qrCodeFirst=false
  &stie=77
  &rnd={随机数}
```

提取 HTML 中 `window.viewData.loginFormData` 的全部键值对。

### 1.3 生成二维码

```
GET https://passport.goofish.com/newlogin/qrcode/generate.do?{上一步提取的全部参数}
```

响应：
```json
{
  "content": {
    "data": {
      "codeContent": "https://login.taobao.com/...",
      "t": "{二维码token}",
      "ck": "{校验key}"
    }
  }
}
```

用 `codeContent` 生成二维码图片，用户用闲鱼 App 扫码。

### 1.4 轮询扫码状态

```
POST https://passport.goofish.com/newlogin/qrcode/query.do
  Content-Type: application/x-www-form-urlencoded
  Body: {步骤1.2提取的全部参数（form编码）}
```

`qrCodeStatus` 枚举：

| 状态 | 含义 |
|------|------|
| `NEW` | 未扫码，继续轮询 |
| `SCANED` | 已扫码但未确认，继续轮询 |
| `CONFIRMED` | 已确认 ✓ |
| `EXPIRED` | 二维码过期 |

**CONFIRMED 注意**：若响应含 `iframeRedirect=true`，表示被风控，按 EXPIRED 处理。

### 1.5 提取登录凭据

CONFIRMED 时从 `Set-Cookie` 获取：
- `unb` — 用户唯一标识
- `_m_h5_tk` — 签名种子（用于后续 MTOP 请求）
- `_m_h5_tk_enc`
- 其他 Cookie 按名称合并保存

`_m_h5_tk` 格式：`{token}_{timestamp}`，下划线前段为签名时使用的 token。

---

## 2. Cookie 续期

### 2.1 静默续期（推荐，优先尝试）

```
① GET https://passport.goofish.com/newlogin/silentHasLogin.do?
    documentReferer=https://www.goofish.com/
    &appName=xianyu
    &appEntrance=xianyu_sdkSilent
    &fromSite=0
    &ltl=true
   Header:
     Cookie: {完整Cookie}
     User-Agent: {UA}
     Accept: application/json
     Referer: https://passport.goofish.com/
     Origin: https://passport.goofish.com

② POST https://passport.goofish.com/ac/account/setLoginSettings.do?
    fromSite=77&appName=xianyu&bizEntrance=web
   Form: status=0

判定: 是否回吐 Set-Cookie → 有则续期成功
      (注意跳过 Max-Age=0 / Expires=1970 的删除类 Cookie)
```

### 2.2 检查登录态

```
POST https://passport.goofish.com/newlogin/hasLogin.do
  Content-Type: application/x-www-form-urlencoded

Form 字段:
  appName=xianyu                    | fromSite=77
  hid={unb}                         | ltl=true
  appEntrance=web                   | _csrf_token={从Cookie提取的XSRF-TOKEN或_csrf_token}
  umidToken=""                      | hsiz={cookie2}
  bizParams=taobaoBizLoginFrom=web  | mainPage=false
  isMobile=false                    | lang=zh_CN
  returnUrl=""                      | isIframe=true
  documentReferer=https://www.goofish.com/
  defaultView=hasLogin              | umidTag=SERVER
  deviceId={cna}

Header:
  User-Agent: {UA}
  Accept: application/json
  Accept-Language: zh-CN,zh;q=0.9
  Referer: https://passport.goofish.com/
  Origin: https://passport.goofish.com
  Cookie: {完整Cookie}
```

响应：
```json
// 有效
{"content":{"data":{"resultCode":0}},"hasError":false}

// 失效
{"content":{"data":{"resultCode":100,"titleMsg":"您的登录态已失效"}},"hasError":false}
```

> ⚠️ **已知问题**：`hasLogin` 对 Web 会话会稳定误报 `resultCode=100`。建议用 MTOP 业务接口二次确认，不要仅据此判定失效。

### 2.3 Cookie 关键字段

| Cookie 名 | 用途 |
|-----------|------|
| `_m_h5_tk` | MTOP 签名种子（格式 `{token}_{timestamp}`） |
| `_m_h5_tk_enc` | 加密令牌 |
| `unb` | 用户唯一标识（登录后才有） |
| `cna` | 设备标识 |
| `cookie2` | 会话标识 |
| `_csrf_token` / `XSRF-TOKEN` | CSRF 防护令牌 |