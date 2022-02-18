### sdk version
- 0.1.84

### gtm/ga
- 記得改 config 帳號（是否提供 default 公用帳號（不在乎 ga 的、沒要用 ga 的？））
- 目前皆使用 revtel.ga 帳號開
- extra: config 是不是都會一直 conflict（不然就讓他 conflict ㄅ）
- Layout/index.js 若有另外加 custom.js，記得 apply ga 相關邏輯。
- gatsby-config remove: gatsby-plugin-google-analytics, gatsby-plugin-google-tagmanager
- sdk version 0.1.77

### api 後端(default 後端拉 BE starter 就會對）
- private profile: 後端也要 enable private profile (舊有資料要 migrate 兩段 provider：user -> profile -> private_profile)
- extra_discount
- coupon owner validation
- checkout resume api
- staff create custom order api
- *線下付款要跟後端講(offline) (BE 要設定 step function 回填物流 id)

others:
- [adminResource](https://github.com/revtel/gatsby-starter/pull/83/commits/b16ab99c6a4d0dfa7b4100dcc01f168911288676)
  - ```
    import {ArticleEditor} from 'rev.sdk.js'
    -> import ArticleEditor from 'rev.sdk.js/Components/ArticleEditor';
    ```
- [(minor) ProfileLayout/ProfileTabs padding fix](https://github.com/revtel/gatsby-starter/pull/83/commits/8813a8a5d73a3862502ae6a99493f596aed092c9)
- [appActions NavUrl](https://github.com/revtel/gatsby-starter/pull/83/commits/23a2b35c436189824f348ecba7b1fe2e9193d48e)
  ```
  // app actions
  async function navigate(nextRoute, options = {message: '', loading: false}) {
  + if (nextRoute instanceof NavUrl) {
  +   nextRoute = nextRoute.toString();
  + }

  if (Plugins.navigate.shouldExecute()) {
    return Plugins.navigate.executeAsync(nextRoute, options);
  }

  // app outlets
  getNewOutlet(
    'routes',
    {
      getRoute: (route, params) => {
        return null;
      },
    },
    {autoDelete: false},
  );
  ```
- [(fix) renderCustomSection fix in ProfileLayout/CheckoutLayout](https://github.com/revtel/gatsby-starter/pull/83/commits/3ee8039d8b520f1497cc366081820763e5eef608)
- [(feat) points in Profile/index.js](https://github.com/revtel/gatsby-starter/pull/83/commits/56a27242e14981ef8f70bce078cc636c82df8cd6)
- [(feat) coupon assign to user](https://github.com/revtel/gatsby-starter/pull/83/commits/ddfe5bb708963fd8461a5549f273f52c76eff13f)
- [(feat) admin resource for private profile comp](https://github.com/revtel/gatsby-starter/pull/83/commits/c8cb816be29502f2a1dbea373f051625da2f91dc)
- [(feat) custom order](https://github.com/revtel/gatsby-starter/commit/33ce9a6639aa034894162cfe291ae7c3bca0b46e)
- [(refactor) LoginModal onRegisterClick/onForgotPasswordClick](https://github.com/revtel/gatsby-starter/blob/ff00a6319a2490efbf42190d75eecbfce32d4ddc/src/AppContext/index.js#L112)
- ps, 貨到付款不支援宅配