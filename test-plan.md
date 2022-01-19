## ec
### login
- 一般登入
  - 輸入錯誤帳號密碼，顯示錯誤訊息
  - 輸入帳號密碼登入
- google signin
  - 點擊 button 導至 provider 頁面，授權後導回 /social-signin 並自動登入
- line signin
  - 同上
- facebook signin
  - 同上

### register
- 一般註冊
  - 填寫註冊 email，至信箱收認證信，點擊信箱連結，至網站輸入密碼，完成註冊
- optional: 已註冊 email 
- optional: 重寄 email

### checkout
- 加入購物車
  - 還沒寫～
- 編輯購物車
  - 還沒寫～
- 刪除購物車商品
- 編輯購物車資訊
- 結帳（信用卡付款）
- 結帳（offline pay）
- offline pay 回填後五碼
- 可看到訂單資訊

### profile
- 編輯 profile email

### product list
- 顯示
  - 點擊不同 category 顯示該 category 下的 product
  - 點擊 product 進入 product detail

### product detail
- 顯示
  - 顯示商品名稱、價錢
  - carousel 切換圖片

## admin
### category
- 編輯 category
  - 左側 menu (ex: 網站設定) 進入 singleton site instance list，點選「產品分類」
  - 編輯類別名稱按下儲存，透過 ec-site product list 看商品列表應顯示更新後的類別名稱 
### product 
- 編輯商品
  - 商品名稱、價格改變，ec-site 同步更新

### order
- 訂單確認
  - 可看到新 checkout 的訂單，確認訂單金額、購買人姓名無誤
- 訂單查詢
  - 還沒補～

### reurl
- 功能  
  - admin product detail 儲存商品資料（og_image 欄位），複製分享連結，至 social provider 貼上，可看到商品預覽，點擊連結可正確跳轉至 product detail

## 待討論
### searchText 搜尋功能，是否自動帶入 product name