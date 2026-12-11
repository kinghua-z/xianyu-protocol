# 闲鱼 H5 交互协议研究

> 对闲鱼（Goofish）H5 端公开网络交互的协议整理，用于**学习、研究与互通性分析**。
> 本项目为**非官方**资料，与闲鱼 / 阿里巴巴集团无任何关联，不代表其官方立场。

[协议文档索引](./00-README.md) · [已知问题](./protocol-08-errors.md) · [使用限制](#使用限制) · [免责声明](#免责声明)

---

## 这是什么

本仓库把闲鱼 H5 端的请求链路整理成可读的协议文档，覆盖登录、网关签名、订单、商品、搜索与 IM 聊天。目标是让开发者理解 H5 客户端与网关之间的**报文结构、签名规则和错误语义**，而不是提供开箱即用的自动化工具。

仓库**只包含文档**，不附带可执行客户端、爬虫或群控程序。

---

## 为什么只开源协议，而不是一个成品？

AI 的发展让「做一个软件」的门槛快速下降：今天借助任意一个 AI 编程工具，几乎都能在很短时间内做出自己想要的工具。真正耗时且重复的部分，往往不是界面和业务逻辑，而是**摸清第三方平台的请求结构、签名规则和错误语义**——每做一次都要重新踩一遍坑。

所以选择只开源协议：

- **减少重复劳动**：把登录、签名、订单、商品、搜索、IM 这些底层事实整理一次，任何人和任何 AI 都不必再从零逆向。
- **把实现交还给使用者**：每个人的账号类型、商品品类、工作流都不同，成品很难通用；而基于协议，你可以按自己的需求构建**属于自己的闲鱼工作台**。
- **便于学习和审计**：文档比成品更透明，你能看清每一步请求在做什么，也更容易判断自己的用法是否合规。
- **避免固化滥用**：成品工具容易被直接用于批量操作、群控等场景；只提供协议，强调的是「理解后自行构建」，把使用边界留给使用者判断。

一句话：**我们开源的是「地图」，不是「车」。** 至于路怎么走、走到哪里，由你自己决定。

---

## 仓库结构

```
xianyu-protocol/
├── README.md               # 项目说明（本文件）
├── LICENSE                 # CC BY-NC-SA 4.0
├── 00-README.md            # 协议文档索引
├── protocol-01-login.md    # 扫码登录 / Cookie 续期
├── protocol-02-mtop.md     # MTOP 网关与签名
├── protocol-03-site.md     # 普通账号 / 鱼小铺站点差异
├── protocol-04-orders.md   # 订单查询 / 虚拟发货
├── protocol-05-publish.md  # 商品发布 / 列表 / 图片 / 下架
├── protocol-06-search.md   # 关键词搜索与筛选
├── protocol-07-chat.md     # IM / LWP WebSocket
└── protocol-08-errors.md   # 错误码与已知问题
```

---

## 面向读者

适合已经了解 HTTP、Cookie、WebSocket 基础，希望理解 H5 端请求如何在网关层组装与签名的人。本文档不讲解如何搭建账号体系，也不提供绕过平台限制的方案。

---

## 协议概览

闲鱼 H5 端由两条链路组成：

```
                ┌──────────────────────────────────────────────┐
  浏览器 / H5   │  MTOP HTTP 网关                              │
  ────────────► │  https://h5api.m.goofish.com/h5/{api}/{ver}/ │  登录 / 订单 / 商品 / 搜索
                └──────────────────────────────────────────────┘

                ┌──────────────────────────────────────────────┐
                │  Goofish WebSocket (LWP)                     │
  ────────────► │  wss://wss-goofish.dingtalk.com/             │  IM 会话 / 消息 / 已读
                └──────────────────────────────────────────────┘
```

- **MTOP HTTP**：表单 POST，`data` 为 JSON 字符串，query 含 11 个固定参数与 `sign` 签名。
- **LWP**：基于 JSON 的轻量推送协议，请求/响应通过 `mid` 关联。

所有业务请求都依赖扫码登录后获得的 Cookie。

---

## 文档索引

| 编号 | 文档 | 内容 |
|------|------|------|
| 00 | [总索引](./00-README.md) | 文档目录与核心概念 |
| 01 | [登录协议](./protocol-01-login.md) | 扫码登录 5 步、Cookie 续期、关键 Cookie 字段 |
| 02 | [MTOP HTTP 协议](./protocol-02-mtop.md) | URL、固定 query、签名算法、header、ret 分类、重试策略 |
| 03 | [站点适配](./protocol-03-site.md) | 普通账号 vs 鱼小铺的身份判定与站点差异 |
| 04 | [订单协议](./protocol-04-orders.md) | 已卖出查询、虚拟发货 |
| 05 | [商品协议](./protocol-05-publish.md) | 分类推荐、发布 payload、图片上传、列表同步、批量下架 |
| 06 | [搜索协议](./protocol-06-search.md) | 关键词搜索、筛选与地区过滤 |
| 07 | [聊天 IM / LWP 协议](./protocol-07-chat.md) | IM Token、WebSocket 注册、会话/消息/已读/创建会话 |
| 08 | [错误码与已知问题](./protocol-08-errors.md) | ret 速查、风控信号、已知坑点 |

---

## 核心概念

| 概念 | 说明 |
|------|------|
| 签名 | `sign = md5(token & t & app_key & data)`，`token` 取 `_m_h5_tk` 下划线前段 |
| AppKey | 闲鱼 H5 为 `34839810`，IM 为 `444e9908a51d1cb236a27862abc769c9` |
| Cookie | `_m_h5_tk`（签名种子）、`_m_h5_tk_enc`、`unb`（用户标识）、`cna`、`cookie2` |
| 站点二元性 | 普通账号走 `www.goofish.com`，鱼小铺走 `seller.goofish.com`，Origin/Referer/header 不同 |
| ret | `SUCCESS::` 成功；`FAIL_SYS_TOKEN_*` 过期；`RGV587` / `FAIL_SYS_USER_VALIDATE` 等为风控 |
| 会话 ID | LWP 中的 `cid`，使用时通常需拼接 `@goofish` |

### 最容易踩的坑

- 上游存在拼写错误 `FAIL_SYS_TOKEN_EXOIRED`，判定过期时必须与 `FAIL_SYS_TOKEN_EXPIRED` 同时匹配。
- `passport.goofish.com/newlogin/hasLogin.do` 对 Web 会话会稳定误报失效，应以 MTOP 业务接口二次确认。
- 订单号为 19 位数字，JSON `number` 会丢精度，需按字符串处理。
- 搜索结果里的 `seller_id` 是加密串，需经 `mtop.idle.web.user.page.head` 换取 `kcUserId` 才能用于 IM。
- 普通账号商品列表的 `totalCount` 不可靠，翻页应依赖 `nextPage`。
- 普通账号没有批量下架接口。

更多见 [protocol-08-errors.md](./protocol-08-errors.md)。

---

## 使用方式：把仓库交给 AI

本仓库最推荐的用法，不是逐页啃文档，而是把它直接作为 AI 编程工具的知识库。

### 1. 打开仓库

用支持读取本地文件的 AI 编程工具（TRAE、Cursor、Claude Code、Codex 等）打开仓库根目录，确保它能读取 `README.md` 和 `protocol-*.md`。

### 2. 直接下指令

例如：

> 这个仓库是闲鱼 H5 协议文档。请先通读 `README.md` 和 `protocol-*.md`，然后帮我做一个闲鱼工作台，功能包括：
> 1. 扫码登录并本地保存 Cookie
> 2. 查看我卖出的订单
> 3. 同步我的在售商品
> 4. 按关键词搜索
> 5. 查看会话列表并收发消息
>
> 只操作我自己的账号，遵守 README 的使用限制。先给出技术方案和目录结构，确认后再写代码。

### 3. 按需裁剪

不必一次做全，可以先挑一两个模块：

| 想做的功能 | 建议先读 |
|-----------|---------|
| 登录 / Cookie 续期 | 01、02 |
| 查订单 / 虚拟发货 | 02、03、04 |
| 发布 / 商品列表 | 02、03、05 |
| 搜索 | 02、06 |
| 聊天 / 消息 | 07 |
| 排查报错 | 08 |

### 4. 建议的协作顺序

1. 让 AI 先读 01 → 02 → 03，产出技术方案；
2. 按模块实现，每完成一个就让它自查签名、站点和 ret 处理；
3. 出错时把 `ret` 原文贴给 AI，对照 08 分析；
4. 不要一次性生成全部代码，分模块验证更可靠。

### 5. 注意事项

- **不要在对话里粘贴真实 Cookie、账号密码或 Token**，让程序在本地读取。
- AI 生成的代码同样受下方「使用限制」约束。
- 先读 [00-README.md](./00-README.md) 能帮助你判断 AI 是否理解正确。
- 文中示例均为**虚构数据**，请勿用真实账号信息、订单或个人信息做示例。

---

## 使用限制

本项目仅供**个人学习、安全研究与互通性分析**。以下用途明确禁止：

- 任何违反闲鱼 / 淘宝 / 阿里巴巴用户协议、平台规则或当地法律法规的行为；
- 批量注册、养号、群控、刷单、虚假交易、恶意营销、骚扰用户；
- 绕过或规避验证码、风控、设备指纹、限流等安全机制；
- 未经授权收集、存储、买卖他人个人信息；
- 商业化的自动化代运营、抢购、铺货、爬取数据等服务；
- 将本项目内容用于攻击、侵入或破坏任何系统。

如果你不确定某个用途是否合规，**默认不要做**，并咨询专业法律意见。

---

## 免责声明

- 本项目为个人研究记录，**非官方文档**，不保证内容的完整性、准确性与时效性。
- 协议可能随时被上游调整；按本文档实现所产生的任何后果由使用者自行承担。
- 作者不对任何人因使用本项目而产生的直接或间接损失负责，包括但不限于账号封禁、数据丢失、法律纠纷。
- 本项目不鼓励、不支持也不授权任何违反平台规则或法律的行为。
- 如权利方认为本仓库内容侵犯其合法权益，请通过仓库 Issue 联系，作者会及时处理或删除。

**这不是法律意见。** 不同司法辖区的规则差异很大，正式使用前请自行评估并咨询律师。

---

## 贡献

欢迎以「完善协议描述、补充错误语义、修正字段说明」为目的的贡献。

- 提交前请确认内容**不含任何真实个人信息、Cookie、Token、订单号或联系方式**；
- 请勿提交可执行的抓取、群控或绕过风控的代码；
- 示例数据必须为虚构值；
- 对存在争议或不确定的内容，请标注来源与验证方式。

---

## License

文档内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可：允许署名、非商业性使用、相同方式共享。

详见 [LICENSE](./LICENSE)。

---

## English Overview

This repository documents the H5 interaction protocol of Xianyu (Goofish) for **learning, research, and interoperability analysis**. It is **unofficial** and not affiliated with Xianyu or Alibaba Group.

The repository contains **documentation only** — no executable client, scraper, or automation tooling. It describes MTOP HTTP request structure and signing, account/site variants, order/item/search endpoints, and the LWP WebSocket chat protocol, plus error semantics and known pitfalls.

**Why only the protocol, not a finished product?** AI has dramatically lowered the cost of building software, but understanding a third-party platform's request structure, signing rules, and error semantics is still repeated work for everyone. We document the protocol once so people and their AI tools can skip the reverse-engineering and build their own Xianyu workspace. We open-source the map, not the car.

**How to use it:** open the repository in an AI coding tool (TRAE, Cursor, Claude Code, Codex, etc.), then ask it to read `README.md` and `protocol-*.md` and build the features you need. A typical prompt: *"This repo documents the Xianyu H5 protocol. Read it, then build me a personal Xianyu workspace with login, order sync, item listing, search, and chat. Only operate my own account and follow the usage restrictions. Give me a plan before writing code."*

**Acceptable use:** personal study and security research only. Any use that violates platform terms, applicable law, privacy rights, or that involves bulk automation, credential abuse, evasion of security controls, or unauthorized data collection is prohibited.

Licensed under CC BY-NC-SA 4.0. Provided "as is", without warranty of any kind.