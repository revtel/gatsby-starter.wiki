### QC
- qc -> on prod branch (our main branch is prod)
- dev -> on stg branch
- BD 避免 4N 週給客戶（剛上 prod）
- 4N 當週 Wed -> Fri prod QC
- regression? hotfix branch 4N 當週解掉（不卡 release 或 上 hotfix）
- scenario -> [test plan](https://github.com/revtel/gatsby-starter/wiki/test-plan)

### 2203 Wed.
- 變更email + 驗證 (W0102)
  - profile 頁面變更/填入 email (email 需經過驗證）
  - dev: private_profile (kyle) get_private_profile / also email
- offline 付款 (W0102)
  - 付款方式新增「offline」
  - 若為 offline，user 訂單可填入轉帳資訊
  - admin order detail 可看到 user 填入的轉帳資訊
- singleton 網站設定
  - 用於全站式單一 instance 的設定
  - 目前支援三種：landing / dynamic_product_category / dynamic_article_category
  - 目前 category 階層最多為三層
- sharing (reurl)
  - 商品新增 share button（顯示於 admin product detail 與 ec product detail）
  - 複製連結後，於其他 social media 分享連結，可看到商品 preview，點擊連結後，會看到 loading 畫面，接著跳到 ec product detail
- custom content
  - project sync with starter 架構調整


### 2207 (BE: W0105 -> 前端年後進/W0202)
- GA
  - predefined GA event
- 提供 extra_discount (ignore)
- 加強 coupon discount
  - admin coupon 新增 assign to user 功能
  - void coupon
  - ec profile 新增 get my coupons
  - coupon 過期或 void 則不會顯示、不可使用
  - 確認是否有扣除數量，不可再使用
- 新增 points discount
  - admin 後台可直接發 points
  - 後端（project config）可設定 points 與現金折抵比例 (ignore)
  - 實作 points 為 balance (無 history log)
  - 目前儲值金與回饋都是用 points field
  - checkout 結帳可選擇是否折抵 points
  - checkout 目前未支援輸入欲折抵的 points 數值 
- checkout resume
  - 預設 expired 為七天 (project 可 config，紅利、coupon 不會還他)
  - 未 expired && 無 order_id
- staff create custom order
  - 不支援宅配
  - 僅支援線下付款，staff 確認訂單金額後，手動切換訂單狀態，前台訂單會切換至已完成
  - 不支援開立發票
  - 不支援物流，需要的資訊 staff 填在附註欄位

### 2211 
- CODE:
  - remove promo pages
  - please use individual actions rather then use AppActions (import directly from module, not using by actions outlet)
- fb pixel + conversion api
- 後台成立自定義訂單 (migrate from pinbar) / ATM 取號目前直接放棄
- [feat] post order info update in dashboard (uncertain: migrate from pinbar)
- checkout resume：前往 checkout 時就成立訂單（可稍後付款）(BE develop first)
- enhance jstorage/s3 -> site-config 全撈，每次 app initial 直接三個都撈回來
- um toogle (config in site-config)
- predefined order status filtering in admin site 乙珊 (W0203 給)
- future: cart / checkout / order 畫面 reference design (往後面的 4N 移動)
- reference design: product variant pin 乙珊 (W0203 給)
- product list pagination