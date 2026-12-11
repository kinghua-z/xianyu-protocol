# 闲鱼商品协议

## 1. 分类推荐

```
POST https://h5api.m.goofish.com/h5/mtop.taobao.idle.kgraph.pc.property.recommend/2.0/
Origin: https://www.goofish.com（固定）

data:
{
  "title": "{商品标题}",
  "desc": "{描述}",
  "spm": "a21ybx.publish.0.0",        // 普通账号
  "publishScene": "pcMainPublish",     // 普通账号
  "bizcode": "pcMainPublish"
}
// 鱼小铺: spm=a21107h.42826273.0.0, publishScene=pcBackendPublish
```

解析：`cardList[].cardData` 中找 `propertyId == "-10000"`，取值：
- `catId` — 分类 ID
- `channelCatId` / `catCateId` — 渠道分类 ID
- `catName` — 分类名
- `tbCatId` — 淘宝分类 ID

---

## 2. 发布商品

### 2.1 普通账号

```
POST https://h5api.m.goofish.com/h5/mtop.idle.pc.idleitem.publish/1.0/

Query 追加: spm_cnt=a21ybx.publish.0.0
Origin: https://www.goofish.com
Referer: https://www.goofish.com/publish

data: {payload}（直接传，见 2.3）
```

### 2.2 鱼小铺

```
POST https://h5api.m.goofish.com/h5/mtop.idle.pc.backend.idleitem.publish/1.0/

Query 追加: idle_site_biz_code=COMMONPRO, spm_cnt=a21107h.42826273.0.0
Header 追加: idle_site_biz_code: COMMONPRO
            Referer: https://seller.goofish.com/?site=COMMONPRO
Origin: https://seller.goofish.com

data: {"inputJson": "{payload JSON 字符串}"}  // payload 包一层 inputJson
```

### 2.3 发布 payload 结构

```json
{
  "freebies": false,
  "itemTypeStr": "b",
  "quantity": "1",
  "simpleItem": "true",

  "imageInfoDOList": [
    {
      "url": "{CDN图片URL}",
      "heightSize": 800,
      "widthSize": 600,
      "major": true,
      "type": 0,
      "status": "done",
      "isQrCode": false,
      "extraInfo": {
        "isH": "false",
        "isT": "false",
        "raw": "false"
      }
    }
  ],

  "itemTextDTO": {
    "title": "{标题}",
    "desc": "{描述}",
    "titleDescSeparate": true
  },

  "itemLabelExtList": [
    {
      "propertyId": "-10000",
      "labelType": "common",
      "from": "newPublishChoice",
      "labelFrom": "newPublish",
      "isUserClick": "1",
      "propertyName": "分类",
      "text": "{分类名称}",
      "properties": "-10000##分类:{channelCatId}##{catName}"
    }
  ],

  "itemPriceDTO": {
    "priceInCent": 4400,
    "origPriceInCent": 8800
  },

  "userRightsProtocols": [
    { "name": "FAST_DELIVERY_48_HOUR", "enable": false },
    { "name": "FAST_DELIVERY_24_HOUR", "enable": false },
    { "name": "NONCONFORMITY_FREE_REFUND", "enable": false }
  ],

  "itemPostFeeDTO": { /* 见 2.4 */ },

  "itemAddrDTO": {
    "divisionId": "{地区ID}",
    "gps": "{GPS}",
    "poiId": "{POI ID}",
    "poiName": "{POI名称}"
  },

  "defaultPrice": false,

  "itemCatDTO": {
    "catId": "{分类ID}",
    "catName": "{分类名称}",
    "channelCatId": "{渠道分类ID}",
    "tbCatId": "{淘宝分类ID}"
  },

  "uniqueCode": "{时间戳}{随机}",
  "sourceId": "pcMainPublish",
  "bizcode": "pcMainPublish",
  "publishScene": "pcMainPublish"
}
// 鱼小铺: sourceId="pcBackendPublish", publishScene="pcBackendPublish"
```

#### 多规格扩展

有 SKU 时追加：

```json
{
  "itemProperties": [
    {
      "propertyName": "{规格名}",
      "supportImage": false,
      "propertyValues": [{ "propertyValue": "{规格值}" }]
    }
  ],
  "itemSkuList": [
    {
      "priceInCent": {分},
      "quantity": {库存},
      "propertyList": [{ "propertyText": "", "valueText": "{SKU名}" }]
    }
  ],
  "itemPriceDTO": {}
}
```

### 2.4 运费模式（itemPostFeeDTO）

| 模式 | 配置 |
|------|------|
| `free`（包邮） | `canFreeShipping: true, supportFreight: true` |
| `distance`（按距离） | `canFreeShipping: false, supportFreight: true, templateId: "-100"` |
| `fixed`（固定邮费） | `canFreeShipping: false, supportFreight: true, postPriceInCent: {分}, templateId: "0"` |
| `template`（运费模板） | `canFreeShipping: false, supportFreight: true, templateId: "-100"` |
| `none`（不设置） | `canFreeShipping: false, supportFreight: false` |

所有模式均含 `onlyTakeSelf: false`。

### 2.5 响应

成功：`ret[0]` 以 `SUCCESS::` 开头，`data.itemId` 为新商品 ID。
失败：`ret[0]` 以 `FAIL_` 开头。

---

## 3. 图片上传

### 请求

```
POST https://stream-upload.goofish.com/api/upload.api?floderId=0&appkey=fleamarket&_input_charset=utf-8
Content-Type: multipart/form-data
  字段: file={图片二进制}

Header:
  Accept: */*
  Cookie: {登录Cookie}
  Origin: 普通 https://www.goofish.com / 鱼小铺 https://seller.goofish.com
  Referer: 普通 https://www.goofish.com/ / 鱼小铺 https://seller.goofish.com/?site=COMMONPRO
  User-Agent: Mozilla/5.0 ... Chrome/146.0.0.0 ...
  X-Requested-With: XMLHttpRequest
```

文件名格式：`publish_api_{UUID}{.ext}`，ext 为 `.jpg/.png/.webp/.gif/.bmp`（从原始图片名推断，默认 `.jpg`）。

### 响应

```json
{
  "success": true,
  "object": {
    "url": "{CDN URL}",
    "pix": "800x600"
  }
}
```

### 注意事项

- 图片需先下载到本地再上传（闲鱼 CDN 不接受直接传 URL）
- 只允许 http/https 协议，禁止内网/回环 IP（防 SSRF）
- 重试策略：`420/429/5xx` 时重试 2 次，间隔 1s/3s

---

## 4. 商品列表同步

### 4.1 普通账号

```
POST https://h5api.m.goofish.com/h5/mtop.idle.web.xyh.item.list/1.0/

Query 追加: spm_cnt=a21ybx.personal.0.0
Origin: https://www.goofish.com

data:
{
  "needGroupInfo": true,    // 首页为 true，后续为 false
  "pageNumber": 1,
  "userId": "{unb}",        // 本账号 unb
  "pageSize": 20
}
```

响应：
```json
{
  "data": {
    "cardList": [
      {
        "cardData": {
          "id": "{商品ID}",
          "title": "标题",
          "priceInfo": { "price": "44.00" },
          "picInfo": { "picUrl": "{图片URL}" },
          "itemStatus": 0
        }
      }
    ],
    "nextPage": true
  }
}
```

`itemStatus`: `0`=在售、`1`=已卖出、`-9`=已删除。
翻页靠 `nextPage`（bool 或 `"true"`），上限 100 页。

### 4.2 鱼小铺

```
POST https://h5api.m.goofish.com/h5/mtop.alibaba.idle.seller.pc.common.item.search/1.0/

Query 追加: spm_cnt=a21107h.42826273.0.0, needLoginPC=true
Header 追加: idle_site_biz_code: COMMONPRO, idle_user_group_member_id: ""
Origin: https://seller.goofish.com

data:
{
  "pageNo": 1,
  "pageSize": 20,
  "bizType": "commonPro",
  "searchRequest": "{}",
  "itemStatus": "0"
}
```

响应：
```json
{
  "data": {
    "data": {
      "itemSearchResponseList": [
        {
          "itemId": "{商品ID}",
          "title": "标题",
          "reservePrice": "44.00",
          "itemImageUrl": "{图片URL}",
          "itemStatus": 0
        }
      ],
      "hasNext": true,
      "total": 50
    }
  }
}
```

翻页：`hasNext` → `total` → 满页判断，上限 100 页。

---

## 5. 批量下架（仅鱼小铺）

```
POST https://h5api.m.goofish.com/h5/mtop.alibaba.idle.seller.pc.item.batch.offline/1.0/

Query 追加: idle_site_biz_code=COMMONPRO, spm_cnt=a21107h.42826273.0.0
Header 追加: idle_site_biz_code: COMMONPRO
Origin: https://seller.goofish.com
Referer: https://seller.goofish.com/?site=COMMONPRO

data:
{
  "itemIds": "id1,id2,id3"    // 逗号分隔，最多 20 个
}
```

普通账号无此接口，闲鱼未开放。

> 合规提示：批量下架仅用于管理本人商品，禁止批量操作他人商品或用于恶意竞争、铺货等用途。