### EC UI 範圍

#### landing (首頁)
- 全客製化

#### product list （產品列表）
- 支援 paging
- 支援 search
- 支援 sorting
- category 是 project 寫死的
- ProductItem 有基礎樣式(包含產品縮圖、名稱、價格），可客製樣式。

#### product detail （產品詳細）
- 全客製化
- Product Variant 產品加價選項（包含不加價，也就是加價為 0 元）
  - 單選題 （ex. 是否要畫框，要加 100 元，不要加 0 元）
  - 多選題 （ex. 要哪一種顏色（黑色特貴），黑色要加 100 元，紅色加 0 元）
  - UI 層面不支援修改
  - [[https://i.imgur.com/jRkSXyX.png|width=320px]]


#### profile （個人資料）
- UI 有基礎模板
- 可以添加新欄位，目前 default 會有的 profile 資訊如下
  - email（信箱）
  - zip | city | district | address （地址資訊）
  - gender（性別）
  - phone（電話）
  - name (姓名)


#### cart （購物車）
- cart item 其中的 `其他 ( else )` 欄位
  - 允許客製化 component 及其連帶的功能
- 不支援 merge product quantity

#### checkout (結帳流程）
- 不支援客製
- `enableInvoiceFeature` filed 可以 toggle 是否使用發票服務
  - 會決定 UI 上是否顯示 invoice section

#### order list (訂單列表）
- 基礎模板 （ GenericResource )
  - 內容可以客製化，但外匡為 ant design table，不建議客製化，如需客製化，趨近於全客製。
  - 非客製化情況下，支援 paging
  - 非客製化情況下，支援 search

#### order detail (訂單詳細）
- 基礎模板
  - 內容可以客製化，但外匡為 ant design collapse，不建議客製化，如需客製化，趨近於全客製。


---

### EC FEATURE 範圍

#### cart (購物車）

- 支援攜帶客製化資料 ( ex. pinbar 中的客製化拼圖原圖，及其尺寸大小 ）

#### checkout (結帳流程）

- 支援 coupon (折價券)
  - 支援低消使用門檻

#### payment (金流）

- 目前支援 3 項付款方式，可以視專案需求修減下述付款方式。
  - atm ATM (取號付款)
  - credit (信用卡付款)
  - cod (貨到付款)

#### logistics (物流)

- 目前支援 2 項物流方式，可以視專案需求修減下述物流方式。 
  - cvs (超商取貨) 
  - home (宅配到府）

- cvs 
  - 目前支援 3 項便利超商，可以視專案需求修減下述便利商店。
    - famimart (全家便利商店)
    - unimart (7-ELEVEn 便利商店）
    - hilife (萊爾富便利商店) ）

- home
  - 目前僅支援 1 項宅配服務 
    - icat (黑貓宅急便)

- 目前不提供物流狀態檢視，專案若有需求需額外洽談。

#### invoice (發票）

- 目前支援 2 項發票類型，可以視專案需求修減下述發票種類。 
  - b2b (三聯式發票)
  - b2c (二聯式發票）

- b2c
  - 目前支援 3 項發票載具類型，可以視專案需求修減下述發票載具種類。 
    - ecpay (綠界電子發票)
    - mobile (手機條碼載具)
    - cdc (自然人憑證載具) 
  - 支援發票捐贈，填寫愛心捐贈碼。

- 開立電子發票會由綠界科技寄送電子發票郵件



#### login (登入註冊）
- line
- google
- facebook
- email

#### article （文章）
- 圖片、影片、行距、字型、顏色
- [[https://user-images.githubusercontent.com/32530956/143981688-2a9ff3ff-ff42-47e9-a11c-8801436e3e08.png|width=320px]]

#### others （其他）
- pdf
- excel
- email


---

## DASHBOARD UI 範圍 (root route: /admin)
#### 表單
#### 表單 listing
