# Travel Companion Enterprise Pro v1.0

可直接部署至 GitHub Pages 的靜態 PWA，不需要 Node.js、React 或資料庫即可先上線測試。

## 已實作的 Sprint

### Sprint 1 — Core App
- App Dashboard
- 今日資訊卡
- Timeline 行程時間軸
- Explore 景點／美食／伴手禮整合搜尋
- PWA、Service Worker、離線快取
- 響應式 Glass UI

### Sprint 2 — Leader Edition
- 角色切換示範
- Leader Dashboard
- 快速點名與統計
- 房間中心
- 機位中心
- 公告發布（儲存在裝置 LocalStorage）
- SOS 緊急聯絡

### Sprint 3 — Enterprise
- Admin Console
- JSON 資料架構
- 使用者資料匯入／匯出
- 本機資料重設
- GitHub Actions 自動部署
- 可延伸多旅程、多語系與 Excel 轉換

### Sprint 4 — Enterprise Pro
- 本機智慧助手 MVP
- 旅遊日記
- 手機照片牆預覽
- 瀏覽器列印／另存 PDF
- 離線優先架構

> 目前角色切換、公告及點名是「單機示範」。GitHub Pages 沒有後端，因此不同手機不會即時同步。需要跨裝置同步時，需接 Firebase、Supabase 或公司 API。

## 30 秒本機預覽

不要直接雙擊 `index.html`，因為瀏覽器會阻擋 JSON `fetch`。

```bash
python -m http.server 8080
```

開啟：`http://localhost:8080`

## GitHub Pages 部署方式 A：GitHub Actions（推薦）

1. 在 GitHub 建立新 Repository，例如 `travel-companion-enterprise-pro`。
2. 將本資料夾內的所有檔案上傳到 Repository 根目錄，確保 `index.html` 位於最上層。
3. Repository → **Settings** → **Pages**。
4. 在 **Build and deployment / Source** 選擇 **GitHub Actions**。
5. 回到 **Actions**，等待 `Deploy Travel Companion to GitHub Pages` 顯示綠色勾勾。
6. Settings → Pages → **Visit site**。

網址通常為：

```text
https://你的帳號.github.io/travel-companion-enterprise-pro/
```

## GitHub Pages 部署方式 B：Deploy from a branch

本專案也能直接由分支部署：

1. Settings → Pages。
2. Source 選擇 **Deploy from a branch**。
3. Branch 選 `main`，Folder 選 `/(root)`。
4. Save。

若採方式 B，可保留 `.nojekyll`，避免 GitHub Pages 使用 Jekyll 處理靜態檔。

## Sprint 1 部署檢查

- `index.html` 在根目錄。
- `data/app-data.json` 可從網站網址直接開啟。
- 重新整理後 Dashboard、Timeline、Explore 均正常。
- 開啟瀏覽器開發者工具確認沒有 404。
- Android Chrome 可看到「安裝應用程式」。

## Sprint 2 部署檢查

- 點右上角色，切換到「領隊」。
- 點名後重新整理頁面，狀態仍保留。
- 發布公告後回首頁，公告可看到。
- `tel:` 電話連結在手機可開啟撥號介面。

注意：點名與公告存在每台手機自己的 LocalStorage，不會同步給其他手機。

## Sprint 3 部署檢查

- 切換為「管理員」。
- 匯出 JSON 備份。
- 清除本機資料後再匯入，確認能還原。
- 每次推送到 `main`，Actions 自動重新部署。
- 若更新 JSON，請將 `service-worker.js` 的 `VERSION` 改成新版本，避免舊快取。

## Sprint 4 部署檢查

- 智慧助手能回答行程、房號與伴手禮示範問題。
- 日記重新整理後仍存在。
- 照片只在目前頁面本機預覽，不會上傳。
- PDF 使用瀏覽器「列印」→「另存為 PDF」。
- 首次有網路開啟後，切成飛航模式再測試主要頁面。

## 更新發布標準流程

```bash
git add .
git commit -m "Update trip data"
git push origin main
```

GitHub Actions 會自動發布。GitHub 官方說明指出，Pages 更新可能需要數分鐘，最久可到約 10 分鐘。

## 資料更新

主要資料在：

```text
data/app-data.json
```

更新完成後，同時修改：

```js
// service-worker.js
const VERSION='tcp-enterprise-pro-v1.0.1';
```

每次增加版本號，可讓使用者取得新快取。

## 隱私與安全

GitHub Pages 是公開靜態網站。請勿放入：

- 護照號碼
- 身分證／居留證號碼
- 出生日期
- 私人電話
- 緊急聯絡人完整資料
- 可識別個人的醫療或飲食敏感資訊

本示範資料已匿名化。正式團員資料建議只使用隨機代碼，或改接具登入與權限的後端。

## 後續雲端同步

需要「領隊發布公告後所有團員立刻看到」或「多人共同點名」時，需加入後端：

- Firebase Authentication + Firestore
- Supabase Auth + Database
- 公司內部 API

GitHub Pages 繼續負責前端，後端負責登入、權限與同步。
