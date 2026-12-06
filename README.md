# AI 快問快答 多人活動版

## 功能
- 學員各自輸入暱稱，等待主持人開始
- 4 道題目，每題 30 秒；答題後自動進入下一題
- 後端統一判分、計時，跨裝置同步排行榜（約每 1.5 秒更新）
- TOP 10：先比答對題數，再比累計答題時間
- 主持人開場、結束、重設、匯出 CSV
- 不需要額外 npm 套件

## 本機啟動
1. 安裝 Node.js 20 或更新版本。
2. 在專案資料夾設定環境變數 ADMIN_KEY 為自行設定的強密碼。
3. 執行 `node server.js`。
4. 主持人開啟 `http://localhost:3000/host`，輸入 ADMIN_KEY。
5. 學員開啟 `http://localhost:3000/`。

macOS / Linux 範例：`ADMIN_KEY='your-strong-password' node server.js`
PowerShell 範例：`$env:ADMIN_KEY='your-strong-password'; node server.js`

## 現場多人使用
部署整個資料夾至可執行 Node.js 的 HTTPS 網站主機（單一實例），設定 ADMIN_KEY 環境變數，啟動指令為 `node server.js`。將公開的首頁網址製成 QR Code 給學員；主持人使用 `/host`。不要把主持人密碼放進 QR Code。

## 重要限制
- **尚未代你上線部署**，直接雙擊 HTML 無法多人連線。
- 目前資料存於伺服器記憶體：重新啟動或平台休眠會清空成績；請活動結束立即匯出 CSV。
- 請使用單一伺服器實例；不支援多實例自動同步。
- 伺服器時間作為計分依據；答題速度不包含題目間等待時間。
- 題目與答案依照使用者提供內容，未另行核實產品正確性。
- 目前為活動原型，正式大型活動建議加上持久化資料庫、流量測試、HTTPS 與更完整的管理驗證。
