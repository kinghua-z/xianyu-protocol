# 闲鱼站点适配

闲鱼账号分**普通账号**与**鱼小铺**，同一业务接口在两种账号下域名、header、API 端点均有差异。

---

## 1. 账号类型判定

```
API: mtop.alibaba.idle.seller.platform.user.business.identity.get
版本: 1.0
Origin: https://seller.goofish.com（固定用卖家站点）
data: {}

判定:
  返回 data.data 非空数组且含 bizCode == "COMMONPRO" → 鱼小铺
  返回空数组 → 普通账号
```

---

## 2. 站点差异

| 维度 | 普通账号 | 鱼小铺 |
|------|----------|--------|
| Origin | `https://www.goofish.com` | `https://seller.goofish.com` |
| Referer | `https://www.goofish.com/` | `https://seller.goofish.com/?site=COMMONPRO` |
| 额外 Query | — | `idle_site_biz_code=COMMONPRO` |
| 额外 Header | — | `idle_site_biz_code: COMMONPRO` |

---

## 3. 站点不匹配错误

当用普通账号的 Origin/header 调用鱼小铺接口（或反之）时，返回：

| 接口 | 错误 |
|------|------|
| 订单 `sold.get` | `PERMISSION_EXCEPTION::无权限访问` |
| 商品发布 | `FAIL_BIZ_IDLE_USER_UNAUTHORIZED` |

遇到此类错误时应**切换站点重试**（用对端 Origin/Referer/header 再次请求）。

---

## 4. 各接口站点对照

| 接口 | 普通账号 API | 鱼小铺 API |
|------|-------------|-----------|
| 商品发布 | `mtop.idle.pc.idleitem.publish` | `mtop.idle.pc.backend.idleitem.publish` |
| 商品列表 | `mtop.idle.web.xyh.item.list` | `mtop.alibaba.idle.seller.pc.common.item.search` |
| 批量下架 | ❌ 未开放 | `mtop.alibaba.idle.seller.pc.item.batch.offline` |
| 订单/搜索/聊天 | 共用同一接口，仅 Origin/header 不同 | 同左 |