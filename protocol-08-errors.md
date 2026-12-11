# 闲鱼错误码与已知问题

## 1. MTOP ret 分类速查

| ret[0] | 含义 | 处理 |
|--------|------|------|
| `SUCCESS::` 开头 | 成功 | |
| `FAIL_SYS_TOKEN_EXOIRED` | Token 过期（上游拼写错误） | 更新 Cookie 后重试 |
| `FAIL_SYS_TOKEN_EXPIRED` | Token 过期 | 更新 Cookie 后重试 |
| `FAIL_SYS_TOKEN_EMPTY` | Token 为空 | 更新 Cookie 后重试 |
| `FAIL_SYS_SESSION` | 会话失效 | 需重新登录 |
| `FAIL_SYS_USER_VALIDATE` | 用户验证失败 | 风控，停止重试 |
| `FAIL_SYS_ILLEGAL_ACCESS` | 非法访问 | 风控，停止重试 |
| `FAST_INVOKE`（含） | 调用过快 | 风控，立即停止调用 |
| `RGV587`（含） | 被挤爆 | 风控，停止重试 |
| `PERMISSION_EXCEPTION` | 站点权限不匹配 | 切换站点重试（见 protocol-03） |
| `FAIL_BIZ_IDLE_USER_UNAUTHORIZED` | 用户无权限 | 切换站点重试 |
| 其他 `FAIL_` 开头 | 业务错误 | 查看具体 message |

## 2. 安全 / 风控信号处理

以下任一出现即视为平台安全拦截，应**立即停止该账号的后续请求并进入冷却**：

- ret 含 `RGV587`
- ret 含 `FAIL_SYS_USER_VALIDATE`
- ret 含 `FAIL_SYS_ILLEGAL_ACCESS`
- ret 含 `FAST_INVOKE`
- 响应文本含 "被挤爆啦"
- 响应为验证 / 滑块等安全页面（含 `punish` / `captcha` 等）

> 本节用于帮助识别“应当停止”的状态，而非提供规避手段。
> 不建议也不支持通过更换 IP / UA / 设备指纹、降低频率或拆分请求来绕过平台风控；
> 命中后应停止自动化调用，遵守平台规则。

## 3. 已知问题

### 3.1 `FAIL_SYS_TOKEN_EXOIRED`

闲鱼上游的拼写错误（少了字母 P），代码中必须同时匹配正确拼写 `FAIL_SYS_TOKEN_EXPIRED` 和错误拼写 `FAIL_SYS_TOKEN_EXOIRED`。

### 3.2 `hasLogin` 误报

`passport.goofish.com/newlogin/hasLogin.do` 对 Web 会话稳定返回 `resultCode=100`（"登录态已失效"），实际 Cookie 仍然有效。不要仅据此判定登录过期，建议用 MTOP 业务接口二次确认。

### 3.3 `_m_h5_tk` 空值签名

初次获取 `_m_h5_tk` 后立即调用 MTOP 时，token 字段可能为空。此时签名算法中 token 传空字符串，公式不变。

### 3.4 订单 ID 精度

`commonData.orderId` 为 19 位数字，JSON 原生 number 类型会丢失精度。建议统一用字符串解析/存储。

### 3.5 搜索 seller_id 是加密串

`mtop.taobao.idlemtopsearch.pc.search` 返回的 `seller_id` 是加密串（如 `QWERTYuiopASDFGH123456==`），不是数字 uid。需通过 `mtop.idle.web.user.page.head` 换成 `kcUserId` 才能用于 IM 创建会话。

### 3.6 普通账号无批量下架接口

闲鱼未开放普通账号的批量下架接口，只有鱼小铺可以调用 `mtop.alibaba.idle.seller.pc.item.batch.offline`。

### 3.7 商品列表 totalCount 不可靠

`mtop.idle.web.xyh.item.list`（普通账号）的 `totalCount` 恒为 0，翻页需靠 `nextPage` 判断。鱼小铺 `common.item.search` 有 `hasNext` 和 `total`。

### 3.8 WebSocket 地址

代码中硬编码 `wss://wss-goofish.dingtalk.com`。请注意此地址可能不是 `zim-goofish.immomo.com`。

### 3.9 聊天 peer_name 可能为空

`listNewestPagination` 中 `peer_name` 仅在对方是最后一条消息发送者时才从 `reminderTitle` 取值。同步推送中 `peer_name` 取自 `extensions.itemTitle`（商品标题）。约 2 成会话的 `peer_name` 为 null。