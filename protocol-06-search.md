# 闲鱼搜索协议

## 1. 关键词搜索

### 请求

```
POST https://h5api.m.goofish.com/h5/mtop.taobao.idlemtopsearch.pc.search/1.0/

Query 追加: valueType=string, spm_cnt=a21ybx.search.0.0, spm_pre=a21ybx.home.searchInput.0
Origin: https://www.goofish.com（固定）

data:
{
  "pageNumber": 1,
  "keyword": "{关键词}",
  "fromFilter": false,
  "rowsPerPage": 20,
  "sortValue": "",
  "sortField": "",
  "customDistance": "",
  "gps": "",
  "propValueStr": "{searchFilter}",
  "customGps": "",
  "searchReqFromPage": "pcSearch",
  "extraFilterValue": "{extraFilter}",
  "userPositionJson": "{}"
}
```

### 参数说明

| 参数 | 说明 |
|------|------|
| `pageNumber` | 页码，从 1 开始 |
| `keyword` | 搜索关键词（必填） |
| `fromFilter` | 是否有筛选条件（有 sort/searchFilter/extraFilter 时为 true） |
| `rowsPerPage` | 每页条数（1~50） |
| `sortValue` | `asc` / `desc` |
| `sortField` | `price` / `create_time` |
| `propValueStr` | 搜索筛选 JSON，见 1.1 |
| `extraFilterValue` | 地区筛选 JSON，见 1.2 |

### 1.1 searchFilter 格式

```
quickFilter:filterPersonal;filterFreePostage;
priceRange:100,500
publishDays:7
```

拼接规则：
- 仅个人卖家 → `quickFilter` 加 `filterPersonal;`
- 仅包邮 → `quickFilter` 加 `filterFreePostage;`
- 价格区间 → `priceRange:{lo},{hi}`（仅一侧时另一侧为 `undefined`）
- 发布天数 → `publishDays:{N};`

### 1.2 extraFilter 地区过滤

```json
// 不限地区
"{}"

// 全国
{"divisionList":[],"excludeMultiPlacesSellers":"0","extraDivision":"{}"}

// 具体地区
{
  "divisionList": [],
  "excludeMultiPlacesSellers": "0",
  "extraDivision": {
    "division": {
      "city": "杭州",
      "area": "西湖区"
    }
  }
}
```

直辖市（北京/天津/上海/重庆）用 `division.area` 而非 `division.city`。

### 响应

```json
{
  "ret": ["SUCCESS::调用成功"],
  "data": {
    "resultList": [
      {
        "data": {
          "item": {
            "main": {
              "exContent": {
                "title": "商品标题",
                "price": "44.00",
                "userNickName": "卖家昵称",
                "imgUrl": ["{图片URL}"],
                "location": "杭州"
              },
              "clickParam": {
                "args": {
                  "seller_id": "QWERTYuiopASDFGH123456==",
                  "item_id": "1000000000000"
                }
              },
              "targetUrl": "https://www.goofish.com/item?id=1000000000000"
            }
          }
        }
      }
    ],
    "resultInfo": {
      "hasNextPage": true
    }
  }
}
```

### 字段提取

| 字段 | 路径 | 说明 |
|------|------|------|
| 商品 ID | `main.{自身}` | main 对象的值即 item_id |
| 标题 | `main.exContent.title` | |
| 价格 | `main.exContent.price` | |
| 图片 | `main.exContent.imgUrl` | 数组 |
| 卖家昵称 | `main.exContent.userNickName` | |
| 卖家 ID | `main.clickParam.args.seller_id` | **加密串**，可用于创建会话（见 protocol-07） |
| 地区 | `main.exContent.location` | |
| 想要人数 | `main.exContent` 中 want/wantcount 类字段 | 格式 "N人想要" |
| 链接 | `main.targetUrl` | 仅 http/https 时使用，回退 `https://www.goofish.com/item?id={id}` |