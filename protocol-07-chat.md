# 闲鱼聊天 IM / LWP 协议

聊天通过 Goofish WebSocket LWP (Lightweight Web Push) 协议实现。

---

## 1. IM Token 获取

```
POST https://h5api.m.goofish.com/h5/mtop.taobao.idlemessage.pc.login.token/1.0/

Query（固定11项 + 追加）:
  dangerouslySetWindvaneParams=%5Bobject%20Object%5D
  smToken=token
  queryToken=sm
  sm=sm
  spm_cnt=a21ybx.im.0.0
  spm_pre=a21ybx.home.sidebar.1.4c053da6vYwnmf
  log_id=4c053da6vYwnmf

Body:
  data={"appKey":"444e9908a51d1cb236a27862abc769c9","deviceId":"{device_id}"}

Header:
  origin: https://www.goofish.com
  referer: https://www.goofish.com/
  cookie: {登录Cookie}
```

响应：
```json
{
  "ret": ["SUCCESS::调用成功"],
  "data": {
    "accessToken": "{im_token}",
    "deviceId": "{device_id}"
  }
}
```

`appKey` `444e9908a51d1cb236a27862abc769c9` 为闲鱼 IM 固定 key。

---

## 2. WebSocket 连接

### 连接地址

```
wss://wss-goofish.dingtalk.com/
```

### 连接 Header

```
Cookie: {登录Cookie}
Origin: https://h5api.m.goofish.com
```

### 注册 `/reg`

连接成功后立即发送：

```json
{
  "lwp": "/reg",
  "headers": {
    "cache-header": "app-key token ua wv",
    "app-key": "444e9908a51d1cb236a27862abc769c9",
    "token": "{imToken}",
    "ua": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/146.0.0.0 ...",
    "dt": "j",
    "wv": "im:3,au:3,sy:6",
    "sync": "0,0;0;0;",
    "did": "{device_id}",
    "mid": "{mid}"
  }
}
```

`mid` 格式：`{rand(0~999)}{13位毫秒时间戳} 0`

### 同步确认 `/r/SyncStatus/ackDiff`

注册后发送：

```json
{
  "lwp": "/r/SyncStatus/ackDiff",
  "headers": { "mid": "{mid}" },
  "body": [
    {
      "pipeline": "sync",
      "tooLong2Tag": "PNM,1",
      "channel": "sync",
      "topic": "sync",
      "highPts": 0,
      "pts": "{now_ms * 1000}",
      "seq": 0,
      "timestamp": "{now_ms}"
    }
  ]
}
```

---

## 3. LWP 协议通用格式

### 请求

```json
{
  "lwp": "/r/Service/operation",
  "headers": { "mid": "{mid}" },
  "body": [ ... ]
}
```

### 响应

```json
{
  "code": 200,
  "headers": { "mid": "{mid}" },
  "body": { ... }
}
```

请求与响应通过 `mid` 关联。`mid` = `{rand(0~999)}{毫秒时间戳} 0`。

---

## 4. 业务操作

### 4.1 会话列表

```
LWP: /r/Conversation/listNewestPagination
Body: [9007199254740991, 50]
      [时间游标, 数量上限]
```

响应 `body.userConvs[]`，每条会话嵌套在 `singleChatUserConversation.singleChatConversation`：

| 字段 | 路径 | 注意 |
|------|------|------|
| 会话 ID | `cid` | 去掉 `@goofish` 后缀 |
| 对方 ID | `pairFirst` / `pairSecond` 中非己方 | 去掉 `@goofish` 后缀 |
| 对方昵称 | `lastMessage.message.extension.reminderTitle` | 仅当 sender==对方时有效，可能为空 |
| 图标 | `singleChatConversation.extension.itemId` 关联的商品图片 | 多级 fallback |
| 摘要 | `lastMessage.message` 内容提取 | |
| 未读数 | `redPoint` | |
| 时间 | `modifyTime` | |

过滤 `peer_id` 为空或 `"0"` 的会话（系统通知）。

### 4.2 消息列表

```
LWP: /r/MessageManager/listUserMessages
Body: ["{session_id}@goofish", false, 9007199254740991, 50, false]
      [cid, ?, 游标, 数量, ?]
```

响应 `body.userMessageModels[]`：

| 字段 | 路径 |
|------|------|
| 发送者 | `message.extension.senderUserId` 去掉 `@goofish` |
| 内容 | `message.content.custom.data` → base64 解码 → `text.text` |
| 时间 | `message.createAt` → 回退 `message.time` |
| 方向 | sender == 己方 → `OUT`，否 → `IN` |
| 已读 | isSelf && `readStatus == 2` → 对方已读 |
| 消息 ID | `message` 中 `uuid`/`mid` |

### 4.3 发送消息

```
LWP: /r/MessageSend/sendByReceiverScope
Body: [
  {
    "uuid": "{uuid4}",
    "cid": "{session_id}@goofish",
    "conversationType": 1,
    "content": {
      "contentType": 101,
      "custom": {
        "type": 1,
        "data": "{base64(json)}"
      }
    },
    "redPointPolicy": 0,
    "extension": { "extJson": "{}" },
    "ctx": { "appVersion": "1.0", "platform": "web" },
    "mtags": {},
    "msgReadStatusSetting": 1
  },
  {
    "actualReceivers": ["{对方uid}@goofish", "{己方uid}@goofish"]
  }
]
```

`content.custom.data` 编码：`base64({"contentType":1,"text":{"text":"{消息文本}"}})`。

> 合规提示：消息发送仅用于正常沟通，禁止批量私信、营销骚扰或垃圾消息。

### 4.4 标记已读

```
LWP: /r/MessageStatus/read
Body: [[{msg_id_1}, {msg_id_2}, ...]]
```

### 4.5 创建会话

```
LWP: /r/SingleChatConversation/create
Body: [
  {
    "pairFirst": "{对方uid}@goofish",
    "pairSecond": "{己方uid}@goofish",
    "bizType": "1",
    "extension": { "itemId": "{商品ID}" },
    "ctx": { "appVersion": "1.0", "platform": "web" }
  }
]
```

`pairFirst`/`pairSecond` 必须是数字 uid。

---

## 5. 卖家 uid 解析

搜索返回的 `seller_id` 是**加密串**（如 `QWERTYuiopASDFGH123456==`），不能直接用于 LWP。需通过 MTOP 转换为数字 uid：

```
POST https://h5api.m.goofish.com/h5/mtop.idle.web.user.page.head/1.0/

Query 追加: spm_cnt=a21ybx.personal.0.0
Origin: https://www.goofish.com

data: { "self": false, "userId": "{加密 seller_id}" }
```

响应：
```json
{
  "data": {
    "baseInfo": {
      "encryptedUserId": "QWERTYuiopASDFGH123456==",
      "kcUserId": "1234567890123",     // ← 13 位数字 uid
      "userType": 1
    }
  }
}
```

取 `baseInfo.kcUserId` 即为可用于 LWP 的数字 uid。

---

## 6. 推送处理

WebSocket 持续接收服务端推送，主要有三种类型：

### 6.1 已读回执

```json
{
  "lwp": "/s/sync",
  "body": {
    "1": ["msg_id_1", "msg_id_2"],
    "2": 2,
    "3": "{session_id}@goofish"
  }
}
```

`"2": 2` 表示已读，`"3"` 为会话 ID。表示对方已读本账号发出的消息。

### 6.2 同步推送包

```json
{
  "body": {
    "syncPushPackage": {
      "syncSessionDTOs": [ ... ],       // 格式1：会话对象数组
      "data": [{ "data": "{base64}" }]  // 格式2：base64 编码的会话
    }
  }
}
```

**格式2** base64 解码后：
```json
{
  "operation": {
    "receiverIds": ["uid1@goofish", "uid2@goofish"],
    "sessionInfo": {
      "sessionId": "{id}",
      "extensions": {
        "ownerUserId": "uid1",
        "extUserId": "uid2",
        "itemTitle": "商品标题",
        "itemId": "{商品ID}"
      },
      "createTime": 1700000000000
    }
  }
}
```

对方 ID 判定：若 `ownerUserId` 在 `receiverIds` 中 → `extUserId`，否则 → `ownerUserId`。

### 6.3 单条消息

```json
{
  "body": [{
    "cid": "{session_id}@goofish",
    "senderId": "{uid}@goofish",
    "content": {
      "text": { "text": "消息内容" },
      "custom": { "data": "{base64}" }
    },
    "timestamp": 1700000000000,
    "isSelf": false
  }]
}
```