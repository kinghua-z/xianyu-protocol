# 闲鱼 MTOP HTTP 协议

闲鱼 H5 端业务接口统一走 MTOP 网关，基于 HTTP POST + form。

---

## 1. URL 构造

```
POST https://h5api.m.goofish.com/h5/{api}/{version}/
```

- `api`：如 `mtop.taobao.idle.trade.merchant.sold.get`
- `version`：如 `1.0`

---

## 2. 固定 Query 参数（11 项，按此顺序）

| 参数 | 值 | 说明 |
|------|----|------|
| `jsv` | `2.7.2` | JS 版本 |
| `appKey` | `34839810` | 闲鱼 H5 固定 AppKey |
| `t` | `{毫秒时间戳}` | 13 位 |
| `sign` | `{MD5}` | 见第 3 节 |
| `v` | `{版本}` | 同 URL 中的 version |
| `type` | `originaljson` | 固定 |
| `accountSite` | `xianyu` | 固定 |
| `dataType` | `json` | 固定 |
| `timeout` | `20000` | 超时（毫秒） |
| `sessionOption` | `AutoLoginOnly` | 固定 |
| `api` | `{api名称}` | 同 URL 中的 api |

---

## 3. 签名算法

```
sign = md5(token & t & app_key & data)
```

- `token`：`_m_h5_tk` Cookie 值中下划线前段。如 `"abc123_456def"` → `"abc123"`
- `t`：毫秒时间戳（字符串）
- `app_key`：`"34839810"`
- `data`：POST body 中 `data` 参数的值（JSON 字符串）

> 首次调用时 token 可能为空，传空字符串即可。

---

## 4. 请求 Header

```
Accept: application/json
Accept-Language: zh-CN,zh;q=0.9
Cache-Control: no-cache
Pragma: no-cache
Content-Type: application/x-www-form-urlencoded
User-Agent: {UA}
Cookie: {登录 Cookie}

Origin: {站点 origin}         -- 见 protocol-03
Referer: {站点 referer}       -- 见 protocol-03

Sec-Ch-Ua: "Not.A/Brand";v="24", "Chromium";v="{N}", "Google Chrome";v="{N}"
Sec-Ch-Ua-Mobile: ?0
Sec-Ch-Ua-Platform: "{platform}"    -- macOS/Windows/Android/Linux
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-site
```

**Sec-Ch-Ua 派生规则**：从 UA 解析 `Chrome/{N}` 取大版本号（默认 133），平台从 UA 推断（含 `Mac`→macOS、`Win`→Windows、`Android`→Android，默认 Windows）。

---

## 5. 请求 Body

```
POST, Content-Type: application/x-www-form-urlencoded
  单一字段: data={JSON字符串}
```

---

## 6. 业务追加 Query 参数

不同接口在固定 11 项之外追加：

| 接口 | 追加参数 |
|------|----------|
| 订单 `sold.get` | `valueType=string`, `spm_cnt=a21107h.42826273.0.0` |
| 商品发布 `pc.idleitem.publish` (普通) | `spm_cnt=a21ybx.publish.0.0` |
| 商品发布 `pc.backend.idleitem.publish` (鱼小铺) | `idle_site_biz_code=COMMONPRO`, `spm_cnt=a21107h.42826273.0.0` |
| 商品列表 `xyh.item.list` (普通) | `spm_cnt=a21ybx.personal.0.0` |
| 商品列表 `common.item.search` (鱼小铺) | `spm_cnt=a21107h.42826273.0.0`, `needLoginPC=true` |
| 批量下架 `item.batch.offline` | `idle_site_biz_code=COMMONPRO`, `spm_cnt=a21107h.42826273.0.0` |
| 搜索 `pc.search` | `valueType=string`, `spm_cnt=a21ybx.search.0.0`, `spm_pre=a21ybx.home.searchInput.0` |
| 卖家信息 `user.page.head` | `spm_cnt=a21ybx.personal.0.0` |
| IM Token `pc.login.token` | `dangerouslySetWindvaneParams=%5Bobject%20Object%5D`, `smToken=token`, `queryToken=sm`, `sm=sm`, `spm_cnt=a21ybx.im.0.0`, `spm_pre=...`, `log_id=...` |
| 分类推荐 `property.recommend` | `spm_cnt` 按站点不同 |
| 卖家身份 `user.business.identity.get` | 无额外 |

---

## 7. 响应结构

```json
{
  "ret": ["SUCCESS::调用成功"],
  "data": { ... },
  "setCookies": ["k=v; Path=/; Domain=.goofish.com; ..."]
}
```

### 7.1 ret 分类

| ret[0] | 含义 | 处理 |
|--------|------|------|
| `SUCCESS::` 开头 | 成功 | 正常解析 data |
| `FAIL_SYS_TOKEN_EXOIRED` | Token 过期（上游拼写错误） | 用新 Set-Cookie 更新后重试 |
| `FAIL_SYS_TOKEN_EXPIRED` | Token 过期（正确拼写） | 同上 |
| `FAIL_SYS_TOKEN_EMPTY` | Token 为空 | 同上 |
| `FAIL_SYS_SESSION` | 会话失效 | 失败，不重试 |
| `FAIL_SYS_USER_VALIDATE` | 用户验证失败 | 风控拦截，不重试 |
| 含 `RGV587` | 被挤爆 | 风控拦截，不重试 |
| 含 `FAST_INVOKE` | 调用过快 | 风控拦截，不重试 |
| `FAIL_SYS_ILLEGAL_ACCESS` | 非法访问 | 风控拦截，不重试 |
| `PERMISSION_EXCEPTION` | 站点权限不匹配 | 尝试切换站点重试 |
| 其他 `FAIL_` 开头 | 业务失败 | 失败 |

> `FAIL_SYS_TOKEN_EXOIRED` 是闲鱼上游的拼写错误（少了一个 P），必须保留作为过期判定条件。

### 7.2 Set-Cookie 处理

`setCookies` 数组（可选）包含新 Cookie。解析规则：
- 跳过空值
- 按 name 合并（同名覆盖）
- 特殊保留 `_m_h5_tk`、`_m_h5_tk_enc`

---

## 8. 错误处理与停止条件

只对**协议层可恢复**的错误做有限重试；遇到安全 / 风控信号必须立即停止。

| 情况 | 处理 |
|------|------|
| `FAIL_SYS_TOKEN_*` 过期 | 用响应 `Set-Cookie` 更新 Cookie 后重试（不计入次数） |
| 安全 / 风控信号（见第 9 节） | **立即停止**，不重试、不调整参数规避 |
| 其他 `FAIL_` 业务错误 | 最多重试 3 次，间隔 1 秒；仍失败则记录并停止 |

> 合规提示：不得通过更换 UA、代理、设备指纹、降低频率或拆分请求等方式规避平台风控。
> 一旦命中风控，应停止该账号的调用并遵守平台规则。

---

## 9. 安全 / 风控信号（命中即停止）

以下任一出现即视为平台安全拦截，**应立即停止该账号的后续请求**：

- `ret` 含 `RGV587`
- `ret` 含 `FAIL_SYS_USER_VALIDATE`
- `ret` 含 `FAIL_SYS_ILLEGAL_ACCESS`
- `ret` 含 `FAST_INVOKE`
- 响应文本含 "被挤爆啦"
- 响应为验证 / 滑块等安全页面（含 `punish` / `captcha` 等）

> 这些信号用于**识别并停止**，不是绕过目标。请勿尝试切换 IP、伪造设备或寻找“绕过”方法。