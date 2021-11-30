[online sdk](https://revsdkjs.netlify.app)

### EC UI 範圍
#### 整體排版分三種（排版可客製）
- admin
- checkout
- profile

#### 首頁
- 全客製化

#### product detail
- 全客製化
- product variant

#### product list
- paging
- search
- category 是p寫死的


#### profile
- 是否支援 extra 欄位？還是都要過後端 / default 欄位有哪些
---

### FEATURE 範圍
#### login
- line (optional)
- google (optional)
- facebook (optional)
- 一般註冊 (optional) (primaryUserType: `email` | `sms` (手機) | `username`)  / 忘記密碼
- note: social signin email 預設都會丟進 profile?
- default 欄位：？

#### article
- 圖片、影片、行距、字型、顏色
- [[https://user-images.githubusercontent.com/32530956/143981688-2a9ff3ff-ff42-47e9-a11c-8801436e3e08.png|width=320px]]

### email
- 寄信功能預設提供：order-create (確切是 payment success) / email register / email forget-pw 
- 其餘寄信時機點另外客製化

#### others
- pdf
- excel
- csv
- email
  - email 模板全客製化


---

## DASHBOARD UI 範圍 (root route: /admin)
> 大量使用 `.json` generate 出來，特殊邏輯另外客製化    
> 例如小和的產品規格，放置於最上方 section 額外做處理，而非放在表單中間區段

#### 表單
- 欄位
  - boolean / array / 圖片上傳 / 檔案上傳 / article
  - button 不可客製
- 工具列 `actionBar` 預設提供 
  - 編輯文章 `article` 取 instance.article 
  - 創建文章 `article` (可使用 form 中的 `rev-article-widget` 取代）
  - 上傳檔案 `file`
- 可客製化區塊
  - 表單最上方
  - 表單最下方（submit button 之上）
#### 表單 listing
- 搜尋（多欄位一起搜尋）
- paging
- 動態調整每頁顯示數量 `pageSizeOptions`
- 排序功能 `sortOptions`
- 批次更新欄位 `canBulkWrite`
- create instance button 不建議客製化，如需客製化，趨近於直接 enable 整頁客製。
- 篩選功能 `filters` 例如訂單狀態
  - [[https://user-images.githubusercontent.com/32530956/144002587-c82e9fcb-8480-4d9c-9b46-08353788fd5e.png|width=300px]] 
- table
  - 詳情 button 可移除 `hasDetailButton`
  - 刪除 button 可移除 `hasDeleteButton`
  - 重新整理 button 不可移除
- 可客製化區塊：
  - table 與 paging 之間
  - [[https://user-images.githubusercontent.com/32530956/144004334-7225ba61-8b20-4337-b48d-1ba940b4ec08.png|width=500px]]
