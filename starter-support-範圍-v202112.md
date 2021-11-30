### EC UI 範圍
#### 首頁
- 全客製化

#### product detail
- 全客製化
- product variant

#### product list
- paging
- search
- category 是p寫死的


#### cart
- cart item 其中的 `其他 ( else )` 欄位
  - 允許客製化 component 及其連帶的功能

#### checkout 
- 不支援客製
- `enableInvoiceFeature` filed 可以 toggle 是否使用發票服務
  - 會決定 UI 上要不要 show invoice section


### profile
- 是否支援 extra 欄位？還是都要過後端 / default 欄位有哪些
---

### FEATURE 範圍

#### payment
- 目前支援 3 項付款方式 （ ATM 取號付款、信用卡付款、貨到付款 ），可以視專案需求增加刪除上述付款方式。


#### invoice
- 目前支援 2 項發票類型 （ b2b (三聯式發票) , b2c (二聯式發票） ），可以視專案需求增加刪除上述發票種類。
- 開立發票「不會」主動寄信 -> 若要寄信（？

#### 物流
- 黑貓？宅配通可否
- 物流狀態 callback？

#### login
- line
- google
- facebook

#### article
- 圖片、影片、行距、字型、顏色
- [[https://user-images.githubusercontent.com/32530956/143981688-2a9ff3ff-ff42-47e9-a11c-8801436e3e08.png|width=320px]]

#### others
- pdf
- excel
- email


---

## DASHBOARD UI 範圍 (root route: /admin)
#### 表單
#### 表單 listing
