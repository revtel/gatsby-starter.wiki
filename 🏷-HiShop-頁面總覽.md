目錄
=================
<!--ts-->
* [頁面總覽](#頁面總覽)
  * [前台](#前台)
  * [後台](#後台)
<!--te-->

頁面總覽
===========
## 前台
* 首頁 `/`
* 商品列表頁 `/products`
* 商品詳細頁 `/product/?id={id}`
* 文章列表頁 `/articles`
* 文章詳細頁 `/article/?id={id}`
* 關於頁 `/about`
* 註冊需求頁 `/register/request`
* 註冊驗證頁 `/register/confirm`
* 忘記密碼需求頁 `/forget-password/request`
* 忘記密碼驗證頁 `/forget-password/confirm`
* 重設密碼確認頁 `/reset-email/confirm`
* 社群登入跳轉頁 `/social-login`
* 會員資料頁 `/profile`
* 會員訂單列表頁 `/profile/orders`
* 會員優惠卷列表頁 `/profile/coupons`
* 結帳第 1 步驟：購物車 `/checkout`
* 結帳第 2 步驟：寄送資訊 `/checkout/info`
* 結帳第 3 步驟：付款 `/checkout/review`

> 分為 browse pages、login pages、checkout pages、articles pages、custom pages 5 大類

[回目錄](#目錄)

## 後台
* 登入頁、首頁 `/admin`
* 會員列表頁 `/admin/users`
* 會員詳情頁 `/admin/users/?action=detail&id={id}`
* 商品列表頁 `/admin/products`
* 商品詳情頁 `/admin/products/?action=detail&id={id}`
* 優惠卷列表頁 `/admin/coupons`
* 優惠卷詳情頁 `/admin/coupons/?action=detail&id={id}`
* 滿額折扣列表頁 `/admin/discount-list`
* 滿額折扣詳情頁 `/admin/discount-list/?action=detail&id={id}`
* 訂單列表頁 `/admin/orders`
* 訂單詳情頁 `/admin/orders/?action=detail&id={id}`
* 待驗訂單 `/admin/orders/pending-offline-order`
* 客製化訂單 (非頁面 modal)
* 文章列表 `/admin/articles`
* 文章詳情 `/admin/articles/?action=detail&id={id}`
* 重設密碼  (非頁面 modal)
* 網站設定 `/admin/site`
* 超商地圖 `/admin/select-cvs`
* 登出 (非頁面)

> 分為 user pages、product pages、coupon pages、discount-list pages、order pages、article pages、site pages 7 大類

[回目錄](#目錄)