# Sprint 1–4 部署與驗收手冊

## 共用原則

每個 Sprint 都使用同一個 Repository 與同一個 GitHub Pages 網址。功能完成後合併到 `main`，GitHub Actions 自動部署；不需要建立四個網站。

建議分支：

- `main`：正式版
- `sprint-1-core`
- `sprint-2-leader`
- `sprint-3-enterprise`
- `sprint-4-pro`

## Sprint 1：Core

1. 從 `main` 建立 `sprint-1-core`。
2. 完成 UI、Timeline、Explore、PWA。
3. 本機用 HTTP server 測試。
4. Pull Request 合併至 `main`。
5. Actions 自動部署。
6. 驗收 PWA 安裝、離線、路徑及資料載入。

## Sprint 2：Leader

1. 從最新 `main` 建立 `sprint-2-leader`。
2. 新增領隊頁、點名、房間、座位、公告與 SOS。
3. 不要把護照或敏感資料提交 GitHub。
4. 合併至 `main`，等待 Actions。
5. 在至少兩款手機測試；目前 LocalStorage 為單機資料。

## Sprint 3：Enterprise

1. 從最新 `main` 建立 `sprint-3-enterprise`。
2. 加入 Admin、資料驗證、匯出與匯入。
3. 若加入 Excel 轉 JSON，轉換應在本機或 Actions 執行，輸出匿名化 JSON。
4. 合併後驗證 workflow 權限：`contents: read`、`pages: write`、`id-token: write`。
5. Settings → Pages 的 Source 必須為 GitHub Actions。

## Sprint 4：Enterprise Pro

1. 從最新 `main` 建立 `sprint-4-pro`。
2. 加入助手、相簿、日記、PDF 與可選雲端服務。
3. API 金鑰不可直接放在前端或 GitHub Repository。
4. 雲端服務設定網域白名單與最小權限。
5. 合併後進行 PWA 更新、離線、效能和手機安裝驗收。

## 回復上一版

GitHub → Actions → 選擇先前成功的部署紀錄可查看版本；實際回復建議使用 Git：

```bash
git revert <commit-sha>
git push origin main
```

Actions 會將回復後的內容重新部署。
