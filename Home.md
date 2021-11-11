
## 進入刻制UI階段時：
### 刻制頁面
1. `mkdir src/CustomTemplates` > 複製 landing & about 到這
2. `AppPages/index.js` landing, about 改成 `src/CustomTemplates` 裡的
3. 新頁面也開在這
### 刻制元件，例：Navbar
1. `cp src/Components src/CustomComponents` > 全部複製過來，之後改都改在這 folder
2. `PageContainer.js` 的 Layout import path 改成 `src/CustomComponents/Layout`

ps. AppPage, PageContainer, custom/renderer 的改動，如果之後有merge conflict，一律使用project 的 modification 即可   