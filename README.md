# 語音報秒碼錶

純 HTML、CSS 與 JavaScript 製作的繁體中文碼錶，無需安裝相依套件。

## 本機預覽

直接以瀏覽器開啟 `index.html` 即可使用。語音播報與防休眠在支援的瀏覽器中可用；防休眠通常需要 HTTPS 或 localhost。

## 發布到 GitHub Pages

此儲存庫已設定 GitHub Actions：推送至 `main` 或手動執行 **Deploy static website to GitHub Pages** 工作流程即可發布。

第一次發布前，請在 GitHub 儲存庫的 **Settings → Pages → Build and deployment** 將來源設為 **GitHub Actions**。發布成功後，工作流程會提供網站網址。

## 操作方式

- **Space、↑、Enter**：開始／暫停／繼續
- **↓、Tab、L**：計時中記錄單圈
- **R**：暫停時重置
- 可在頁面底部展開「自定義開始 / 計圈按鍵」綁定藍牙鍵盤按鍵；設定會儲存在瀏覽器中，按 Esc 可取消綁定。
- 可選擇播報單圈時間，或同時播報單圈與總時間。
- iPhone 首次使用時，請點「測試語音」或「開始」解除 Safari 語音限制，並確認側邊靜音開關已關閉。