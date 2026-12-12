# MOVIE NIGHT｜免登入推薦表單設定

新版推薦表單會把訪客提交的內容寫入 Google 試算表，不需要訪客登入 GitHub，也不會公開顯示推薦內容。

## 1. 建立收件試算表
1. 登入 Google，建立一份新的 Google 試算表，名稱例如「MOVIE NIGHT 作品推薦收件匣」。
2. 在試算表選單點「擴充功能 → Apps Script」。
3. 刪除編輯器原本的範例程式，將本套件的 `MOVIE_NIGHT_Google_Apps_Script.gs` 全部內容貼上並儲存。

## 2. 部署接收網址
1. Apps Script 右上角點「部署 → 新增部署作業」。
2. 類型選「網頁應用程式」。
3. 「執行身分」選「我」。
4. 「誰可以存取」選「任何人」（若 Google Workspace 管理政策不允許匿名存取，需改用個人 Google 帳號或其他表單服務）。
5. 點部署，依 Google 提示授權。
6. 複製部署完成後的網頁應用程式網址，格式通常為 `https://script.google.com/macros/s/.../exec`。

## 3. 把網址放進網站
1. 打開 `index.html`，搜尋 `MOVIE_NIGHT_RECOMMENDATION_ENDPOINT`。
2. 將 `請貼上你的_GOOGLE_APPS_SCRIPT_WEB_APP_URL` 替換成剛剛複製的完整網址，保留單引號。
3. 儲存，將更新後的 `index.html` 上傳到 GitHub Repository，覆蓋舊檔案。

## 4. 測試
1. 開啟正式 MOVIE NIGHT 網站，送出一筆測試推薦。
2. 打開 Google 試算表，確認是否新增「作品推薦收件匣」工作表與資料列。
3. 如果修改 Apps Script 程式，請到「部署 → 管理部署作業 → 編輯」並建立新版本，再測試。

## 注意事項
- 訪客不需要 Google 或 GitHub 帳號；收件人（你）需要登入 Google 管理試算表。
- 表單資料由 Apps Script 寫入你的試算表；請勿將試算表設為公開可編輯。
- Apps Script 網頁應用程式若設為「任何人」，任何知道網址的人都可能呼叫它。這個簡易版本有欄位長度限制，但沒有 CAPTCHA 或完整防垃圾訊息機制。若日後收到大量垃圾內容，再加上驗證或限流。
- 網頁端使用 `no-cors` 送出，因此瀏覽器無法讀取 Google 回傳的實際結果；畫面顯示送出提示不等同伺服器端已驗證成功。請以試算表是否收到資料作最後確認。
- Google Apps Script 的匿名存取選項可能受帳號類型、地區或 Workspace 管理政策限制。
