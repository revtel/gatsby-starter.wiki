### QC
- qc -> on production branch
- dev -> on stg branch
- BD 避免 4N 週給客戶（剛上 prod）
- 4N 當週 Wed -> Fri prod QC
- regression? hotfix branch 4N 當週解掉（不卡 release 或 上 hotfix）
- scenario -> [test plan](https://github.com/revtel/gatsby-starter/wiki/test-plan)

### W0103 Wed.
- 變更email + 驗證 (W0102)
  - profile 頁面變更/填入 email (email 需經過驗證）
  - private_profile (kyle) get_private_profile / also email
- offline 付款 (W0102)
  - 付款方式新增「offline」
  - 若為 offline，user 訂單可填入轉帳資訊
  - admin order detail 要看到轉帳資訊
- singleton (landing / dynamic_product_category / dynamic_article_category
- custom content
- sharing (reurl)


### W0201
- 

### W0202 (BE: W0105 -> 前端年後進)
- 提供 extra_discount (jamie) / FE ignore
- 加強 coupon discount (jamie)
  - admin coupon 新增 assign to user 功能
  - void coupon
  - profile 新增 get my coupons
- 紅利回饋
  - admin 可直接發紅利