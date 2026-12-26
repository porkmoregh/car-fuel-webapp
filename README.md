# 車輛油耗與保養資訊主頁（可安裝手機 PWA Web App）

將 Google 試算表「油耗」轉換為**真正可安裝在 Android / iOS 桌面的獨立 PWA App**，具備獨立 App 圖示、全螢幕啟動（無網址列與 Google 橫幅），並即時雙向同步您的 Google 試算表（`T-ROC`、`HRV`、`CRV5`、`CRV2`、`T-ROC 保養`、`HRV 保養`）。

## 檔案清單

- `index.html` — 手機優先 PWA 前端（含即時試算表連線、快取秒開、一鍵安裝提示）
- `manifest.json` — Android Chrome / iOS 安裝清單（`standalone` 全螢幕模式）
- `sw.js` — Service Worker（滿足 Chrome PWA 安裝條件並快取介面）
- `icons/icon-192.png`、`icons/icon-512.png`、`icons/icon-maskable-512.png` — 專屬 App 桌面圖示
- `Code.gs` — Google Apps Script JSON API 後端（含選填密碼 `API_TOKEN` 保護）

---

## 如何在 Android Chrome 真正「安裝應用程式」並建立桌面圖示

Google Apps Script 預設頁面包在 `iframe` 中，Android Chrome 無法辨識為可安裝 PWA。改用「**獨立免費靜態空間托管 PWA ＋ Apps Script API**」即可 100% 啟用安裝功能：

### 步驟 1：更新 Google 試算表的 Apps Script（作為後端 API）

1. 開啟試算表「油耗」→ **擴充功能 → Apps Script**。
2. 將 `Code.gs` 內容全部貼上覆蓋。
3. **建議設定保護密碼**：在 `Code.gs` 第 15 行把 `const API_TOKEN = '';` 改成自己的密碼（例如 `const API_TOKEN = '2026car';`），避免網址外流被他人存取。
4. 點右上角 **部署 → 新增部署作業 → 網頁應用程式**：
   - 執行身分：**我**
   - 誰可以存取：**任何人**（跨網域 API 呼叫需要此選項，安全性由 `API_TOKEN` 把關）
5. 複製產生的 **`https://script.google.com/macros/s/.../exec`** 網址。

### 步驟 2：將本資料夾發佈到免費 HTTPS 空間（3 選 1）

- **最快免 Git（10 秒）— Netlify Drop**：開啟 `https://app.netlify.com/drop`，把整個 `car-fuel-webapp` 資料夾拖進去即可取得 HTTPS 網址。
- **Cloudflare Pages（Direct Upload）**：登入 Cloudflare → Workers & Pages → Create → Pages → Upload assets → 上傳本資料夾。
- **GitHub Pages**：建立 Repo 推送本資料夾 → Settings → Pages → 選擇 `main` 分支根目錄。

### 步驟 3：在 Android Chrome 安裝到主畫面

1. 用 **Android Chrome**（不要用 LINE 內建瀏覽器或無痕模式）開啟步驟 2 的 HTTPS 網址。
2. 點畫面右上角 **⚙ 設定按鈕** → 貼上步驟 1 的 Apps Script `/exec` 網址與密碼 → 點 **「連線並同步」**。
   - *快捷小技巧*：也可直接開啟 `https://你的PWA網址/?api=你的AppsScript網址&token=你的密碼`，開啟一次即自動儲存並清除網址參數。
3. 點畫面上方的 **「安裝 App」按鈕**（或 Chrome 右上角 `⋮` → **安裝應用程式** / **加到主畫面**）。
4. 手機桌面與應用程式抽屜會出現專屬藍色油槍圖示，點開即為**全螢幕原生 App 體驗**！
