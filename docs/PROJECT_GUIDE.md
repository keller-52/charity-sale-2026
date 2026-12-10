# 專案技術說明書：預約模組實作與 GitHub 接入／截圖指南

本文件詳細說明「暖冬手作坊 · 2026 創意慈善展賣會」網站的架構設計、**純前端預約模組實作原理**、**如何接入 GitHub Pages / GitHub Issues / Formspree**，以及**如何截取網站高清畫面並嵌入 GitHub README 展示**。

---

## 一、預約模組是如何實現的？

由於 GitHub Pages 屬於純靜態網站託管服務（不運行 Node.js、Python 或資料庫伺服器），本專案採用 **「前端狀態驅動 + 憑證即時渲染 + 三通道資料對接」** 的架構，確保零伺服器成本也能提供完整、可靠的預約體驗：

### 1. 狀態管理與自動計價（「買二送一」邏輯）
在 `index.html` 的 `<script>` 區塊中，透過單一 `state` 物件統一管理購物車數量、自訂字母陣列、質感預覽樣式與預約紀錄：
- `computeTotals(cart)` 根據單價（防蚊磚 5 元、手工皂 10 元、傳國玉璽 20 元）自動計算原價小計，並以 `Math.floor(brickQty / 3)` 自動套用「防蚊磚買二送一」折抵。
- 當使用者選到 2 塊（`brickQty % 3 === 2`）時，介面會自動彈出提示條與「+ 免費加 1 塊」按鈕，提醒同學領取免費贈品。

### 2. 「無找零」最佳面額演算法
依據《2026 創意慈善展賣會章程》的「無找零」交易規則，`formatExactChange(amount)` 使用貪心演算法，依序將總金額分解為 `[100, 50, 20, 10, 5]` 元面額組合（例如 `25 元 → 1 × 20元紙幣 + 1 × 5元硬幣`），在預約表單與電子憑證中即時提醒購買者準備正確現金。

### 3. 26 字母即時拼字與雙向同步
- 支援鍵盤直接輸入（`#direct-letter-input` 自動過濾非 A–Z 字元並轉大寫）及點擊 A–Z 虛擬鍵盤。
- 提供三種立體 3D CSS 質感預覽（暖杏 `wax-tile-cream`、草本綠 `wax-tile-herbal`、金箔感 `wax-tile-goldfoil`），並自動同步寫入表單的「自訂字母與備註」欄位，亦可一鍵依字母數同步防蚊磚數量。

### 4. 高清 PNG 電子預約憑證生成（HTML5 Canvas）
提交預約後，除了產生唯一預約編號（`CS26-XXXX`），`downloadVoucherPng(rec)` 會在瀏覽器端動態建立 `960 × 620` 的離屏 `<canvas>`，繪製深松綠頂部橫幅、燙金邊框、預約編號、品項明細、字母備註與無找零面額建議，最後透過 `canvas.toDataURL('image/png')` 觸發下載，讓同學可直接存入手機相簿或傳給組員留貨。

### 5. 本機持久化與資料匯出
- 所有預約紀錄透過 `localStorage`（以 `try/catch` 包裹防止隱私模式報錯）保存於「我的預約紀錄」分頁，支援關鍵字搜尋、單筆刪除、重新開啟憑證與複製文字。
- 提供 **匯出 CSV** 功能（自動加入 UTF-8 BOM `\uFEFF`，避免 Excel 開啟中文亂碼），方便統計與核對。

---

## 二、如何部署並接入到 GitHub？

### 步驟 A：上傳並開啟 GitHub Pages（必做）
1. 登入 GitHub，點擊右上角 **+** → **New repository**，輸入名稱（如 `charity-sale-2026`），勾選 **Public**，點選 **Create repository**。
2. 點擊 **uploading an existing file**（或使用 Git CLI 推送），將解壓縮後的 `index.html`、`.nojekyll`、`README.md`、`assets/`、`docs/` 全部上傳至根目錄並 Commit。
   - **為什麼需要 `.nojekyll`？** 避免 GitHub 預設使用 Jekyll 編譯器處理檔案，確保所有圖片與資料夾原樣快速載入。
3. 前往儲存庫 **Settings → Pages**：
   - **Source**：`Deploy from a branch`
   - **Branch**：`main` / `/ (root)` → 點擊 **Save**。
4. 重新整理頁面約 1 分鐘後，頂部會出現正式網址：`https://<用戶名>.github.io/<儲存庫名稱>/`。

### 步驟 B：進階接入「雲端集中收集預約」（二選一，完全免費）

#### 方案 1：接入 GitHub Issues 作為免費預約看板（推薦給資訊科技班！）
1. 打開 `index.html`，找到頂部腳本設定區：
   ```javascript
   const GITHUB_REPO = '';
   ```
2. 填入你的儲存庫路徑，例如：
   ```javascript
   const GITHUB_REPO = 'xukai-dev/charity-sale-2026';
   ```
3. 推送更新後，預約成功彈窗會自動出現 **「同步提交至 GitHub Issues 預約看板」** 按鈕；點擊後會自動帶入預約標題與完整內容開啟新 Issue，你們團隊在 GitHub Issues 頁面就能統一管理、加標籤（如 `已留貨`、`已取貨`）並結案！

#### 方案 2：接入 Formspree 自動寄信到組員信箱
1. 前往 [Formspree](https://formspree.io/) 免費註冊並建立新表單，取得專屬 URL（例如 `https://formspree.io/f/abcd1234`）。
2. 在 `index.html` 中填入：
   ```javascript
   const FORMSPREE_ENDPOINT = 'https://formspree.io/f/abcd1234';
   ```
3. 推送更新後，每當有同學提交預約，網頁會在背景自動發送 `POST` JSON 請求至 Formspree，組員信箱立刻收到完整預約單，同學完全無需手動複製！

---

## 三、如何截取網站高清畫面並展示到 GitHub？

如果你希望在 GitHub 儲存庫首頁（`README.md`）中附上精美的網站預覽截圖，可依以下步驟操作：

### 1. 截取高清網頁畫面（無需額外軟體）
- **電腦版全頁或首屏截圖（Chrome / Edge）**：
  1. 打開你部署好的 GitHub Pages 網址。
  2. 按 `F12` 開啟開發者工具，按 `Ctrl + Shift + P`（macOS 為 `Cmd + Shift + P`）打開命令選單。
  3. 輸入 `Capture screenshot`（截取當前首屏）或 `Capture full size screenshot`（截取完整長圖），按 Enter 即可自動下載無損 PNG 截圖。
- **手機版響應式截圖**：
  1. 在開發者工具點擊左上角「手機/平板切換圖示」（`Ctrl + Shift + M`），選擇 `iPhone 14 Pro` 等裝置尺寸。
  2. 同樣使用 `Capture screenshot` 即可得到手機版預覽圖。

### 2. 上傳截圖並在 GitHub `README.md` 中引用
1. 在你的 GitHub 儲存庫內建立 `docs/screenshots/` 資料夾，上傳剛剛截好的圖片（例如 `hero-desktop.png`、`studio-reserve.png`）。
2. 編輯 `README.md`，貼上以下 Markdown 語法即可呈現雙欄對齊的精美預覽：
   ```markdown
   ## 📸 網站預覽截圖

   | 首頁主視覺 | 26 字母拼字與預約工坊 |
   | :---: | :---: |
   | ![首頁主視覺](./docs/screenshots/hero-desktop.png) | ![預約工坊](./docs/screenshots/studio-reserve.png) |
   ```
3. 儲存 Commit 後，回到儲存庫首頁即可看到高清網站預覽圖！

---

## 四、已啟用的 Supabase 雲端預約後台（`admin.html`）

本專案已接入 **Supabase Postgres + Auth + Realtime**，提供免登入預約同步與獨立後台管理頁面（`admin.html`）：

### 1. 資料流與隱私保護（RLS 隔離）
- **前台匿名寫入**：同學在 `index.html` 點擊「確認無誤，正式預約」時，前端透過 Publishable Key 呼叫 `POST /rest/v1/reservations`（搭配 `Prefer: return=minimal`）自動寫入雲端，同時產生一組 128-bit 隨機 `cancel_token` 保存在本機 `localStorage`；若在同裝置點擊「取消預約」，會透過 `cancel_reservation_by_token(p_code, p_cancel_token)` RPC 安全核對並將雲端訂單標記為 `cancelled`。
- **防窺探保護**：資料庫對 `public.reservations` 啟用了 **Row Level Security (RLS)** 並撤銷 `anon` 的 `SELECT / UPDATE / DELETE` 權限。任何未經授權的訪客都無法讀取或竄改他人預約內容。
- **管理員白名單**：僅當登入帳號的信箱位於 `private.admin_emails` 內且已完成信箱驗證（`email_confirmed_at IS NOT NULL`）時，才能透過 `admin.html` 讀取、核銷狀態、填寫內部備註、匯出 CSV 或刪除測試紀錄。

### 2. 如何新增其他組員為管理員？
1. 讓組員在 Supabase Dashboard → **Authentication → Users** 建立帳號（或於 `admin.html` 註冊並驗證信箱）。
2. 在 Supabase SQL Editor 執行以下指令將組員信箱加入白名單：
   ```sql
   insert into private.admin_emails (email)
   values ('teammate@example.com')
   on conflict (email) do nothing;
   ```
