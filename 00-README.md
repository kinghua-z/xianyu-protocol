# 闲鱼交互协议文档

> 对闲鱼 H5 端网络交互的协议整理，供学习、研究与互通性分析参考。
> 非官方资料，与闲鱼 / 阿里巴巴集团无关，内容可能随上游调整而变化。

> 项目说明、使用限制与许可证见 [README.md](./README.md)。

## 协议文档索引

| 编号 | 文档 | 内容 |
|------|------|------|
| 01 | [登录协议](./protocol-01-login.md) | 扫码登录 5 步、Cookie 续期（silentHasLogin/hasLogin） |
| 02 | [MTOP HTTP 协议](./protocol-02-mtop.md) | URL 构造、11 个固定 query、签名算法、header 集、ret 分类 |
| 03 | [站点适配](./protocol-03-site.md) | 普通账号 vs 鱼小铺的身份判定、Origin/Referer/API 差异 |
| 04 | [订单协议](./protocol-04-orders.md) | 已卖出查询（sold.get）、虚拟发货（consign.dummy） |
| 05 | [商品协议](./protocol-05-publish.md) | 分类推荐、发布/下架、商品列表同步、图片上传 |
| 06 | [搜索协议](./protocol-06-search.md) | 关键词搜索、filter 拼接、地区过滤 |
| 07 | [聊天 IM / LWP 协议](./protocol-07-chat.md) | IM Token、WebSocket /reg、会话/消息/已读/创建会话 |
| 08 | [错误码与已知问题](./protocol-08-errors.md) | ret 分类速查、风控信号、已知坑点 |

## 核心协议

闲鱼 H5 端提供两种交互协议：

- **MTOP HTTP** — `https://h5api.m.goofish.com/h5/{api}/{v}/`，承载登录、订单、商品、搜索
- **Goofish WebSocket (LWP)** — `wss://wss-goofish.dingtalk.com/`，承载 IM 聊天

所有请求需携带扫码登录获取的 Cookie。

## 关键概念

- **签名**：`md5(_m_h5_tk_token & t & app_key & data)`
- **Cookie 核心字段**：`_m_h5_tk`（签名种子）、`unb`（用户标识）、`_m_h5_tk_enc`
- **站点二元性**：普通账号（`www.goofish.com`）与鱼小铺（`seller.goofish.com`），Origin/Referer/header 不同
- **ret 分类**：`SUCCESS::` 成功、`FAIL_SYS_TOKEN_EXOIRED/EXPIRED/EMPTY` 过期重试、`RGV587`/`FAIL_SYS_USER_VALIDATE` 风控