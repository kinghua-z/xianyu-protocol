# 闲鱼订单协议

## 1. 已卖出订单查询

### 请求

```
POST https://h5api.m.goofish.com/h5/mtop.taobao.idle.trade.merchant.sold.get/1.0/

Query（固定11项 + 追加）:
  valueType=string
  spm_cnt=a21107h.42826273.0.0

Origin/Referer: 按站点（见 protocol-03）

data:
{
  "pageNumber": 1,
  "rowsPerPage": 30,
  "orderIds": "",
  "queryCode": "ALL",
  "orderSearchParam": "{}"
}
```

### 响应

```json
{
  "ret": ["SUCCESS::调用成功"],
  "data": {
    "module": {
      "totalCount": 100,
      "items": [
        {
          "buyerInfoVO": {
            "buyerId": 78392312,
            "name": "张三",
            "phone": "138****0000",
            "address": "某省某市...",
            "userNick": "t***t"
          },
          "itemVO": {
            "title": "Kuwayo头盔，全新未使用",
            "itemPicUrl": "http://img.alicdn.com/..."
          },
          "priceVO": {
            "totalPrice": "44.00",
            "auctionPrice": "44.00",
            "postFee": "0.00",
            "discountFee": "0.00"
          },
          "commonData": {
            "orderId": 1234567890123456789,
            "itemId": 1000000000000,
            "orderStatus": "交易成功",
            "createTime": "2026-09-20 19:31:19",
            "paySuccessTime": "2026-09-21 14:31:16",
            "consignTime": "2026-09-24 09:15:08",
            "finishTime": "2026-10-01 16:03:20",
            "companyName": "某快递",
            "mailNo": "000000000000000"
          },
          "columnVOList": [
            {
              "name": "发货/退款状态",
              "contentVOList": [{ "key": { "text": "交易成功" } }]
            }
          ]
        }
      ]
    }
  }
}
```

### 翻页

- 每页 30 条（`rowsPerPage`）
- 从 `data.module.totalCount` 计算总页数 `ceil(totalCount/30)`
- 上限 100 页
- `totalCount` 不可用时尝试 `nextPage` 判断

### 字段映射

| 字段 | 路径 | 注意 |
|------|------|------|
| 订单号 | `commonData.orderId` | 19 位，需用字符串保存避免精度丢失 |
| 买家 ID | `buyerInfoVO.buyerId` | |
| 买家名 | `buyerInfoVO.name` | |
| 商品 ID | `commonData.itemId` | |
| 标题 | `itemVO.title` | |
| 价格 | `priceVO.totalPrice` | 字符串 "44.00" |
| 状态 | `columnVOList[0].contentVOList[0].key.text`，回退 `commonData.orderStatus` | |
| 物流单号 | `commonData.mailNo` | |
| 创建时间 | `commonData.createTime` | "2026-09-20 19:31:19" |
| 付款时间 | `commonData.paySuccessTime` | |
| 发货时间 | `commonData.consignTime` | |
| 收货地址 | `buyerInfoVO.address` | |
| 买家昵称 | `buyerInfoVO.userNick` | |

---

## 2. 虚拟发货

```
POST https://h5api.m.goofish.com/h5/mtop.taobao.idle.logistics.merchant.consign.dummy/1.0/

Origin/Referer: 按站点

data:
{
  "orderId": "{订单号}",
  "tradeText": "{发货文案}",
  "picList": ["{图片URL}"]      // 可选，最多 3 张
}
```

`tradeText` 最多 200 字符。
若站点不匹配返回权限错误，尝试切换站点重试。

> 合规提示：虚拟发货仅用于本人真实订单的正常履约，禁止用于刷单、虚假交易或伪造物流信息。