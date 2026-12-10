# 暖冬手作坊 · 2026 創意慈善展賣會官方預約網站

> 高二 C 班化學科「研學產」實踐作品展示與線上預約平台  
> 展賣日期：**2026 年 12 月 14 日 – 18 日**｜展賣所得將用於公益捐贈  
> **製作團隊**：許凱、陳子昊、陳子琪、洪宇澤、毛浚楊

---

## ✨ 網站核心亮點

- **動態開幕倒數 & 飄雪氛圍**：即時倒數至 2026 年 12 月 14 日 13:15 開幕，搭配可開關的輕量 Canvas 冬日飄雪。
- **9 張實拍作品畫廊 + 左右切換燈箱**：支援按分類篩選（聖誕手工皂／字母防蚊磚／傳國玉璽／實驗室工藝與禮盒），點擊可全螢幕鍵盤左右瀏覽。
- **預設套餐 + 26 字母雙向自動同步工坊**：預約介面預設載入人氣「暖冬雙享」套餐並可一鍵切換三款免找零套餐；輸入或點選 A–Z 字母即自動同步防蚊磚購買數量，提供「暖杏／草本綠／金箔感」三種質感預覽。
- **智慧預約系統（純前端零後端）**：自動計算「買二送一」優惠與「無找零」最佳面額（5/10/20/50/100 元），送出即生成可下載的 **高清 `.png` 電子預約憑證**、`.txt` 預約單、一鍵複製文字，並支援本機紀錄搜尋、匯出 `.csv`，以及可選接入 **GitHub Issues** 或 **Formspree**。

---

## 📁 檔案結構

```text
.
├── index.html                 # 完整單頁網站（HTML + Tailwind CSS + 原生 JavaScript）
├── .nojekyll                  # 告知 GitHub Pages 直接發佈靜態檔，略過 Jekyll 編譯
├── assets/
│   └── images/                # 11 張已最佳化的產品實拍與彩蛋圖片
├── docs/
│   └── PROJECT_GUIDE.md       # 詳細技術說明：預約模組實作原理、GitHub 接入與截圖上傳教學
└── README.md                  # 本專案說明檔
```

---

## 🚀 3 分鐘部署至 GitHub Pages

1. 在 GitHub 建立新的公開儲存庫（例如 `charity-sale-2026`）。
2. 將本壓縮包解壓後的**所有檔案與資料夾**上傳至儲存庫根目錄（確保 `index.html` 在最外層）。
3. 進入儲存庫的 **Settings → Pages**。
4. 在 **Build and deployment → Source** 選擇 **Deploy from a branch**，分支選擇 `main`、資料夾選擇 `/ (root)`，點擊 **Save**。
5. 等待約 1–2 分鐘，即可透過 `https://<你的用戶名>.github.io/<儲存庫名稱>/` 公開訪問！

> 💡 詳細的**預約模組實作原理**、**GitHub Issues / Formspree 接入教學**與**如何截取網站畫面並展示到 GitHub README**，請參閱 [`docs/PROJECT_GUIDE.md`](./docs/PROJECT_GUIDE.md)。

## 後續如何快速修改價格？

打開 `index.html`，搜尋 `SITE_CONFIG`，只需修改最上方的單價與套餐價數字：

```js
const SITE_CONFIG = {
  PRICES: { brick: 5, soap: 10, seal: 20 },
  BUNDLES: {
    trio:     { brick: 3, soap: 0, seal: 0, bundlePrice: 10, name: '字母三重奏' },
    duo:      { brick: 3, soap: 1, seal: 0, bundlePrice: 15, name: '暖冬雙享組' },
    imperial: { brick: 3, soap: 1, seal: 1, bundlePrice: 30, name: '御賜尊享全套' }
  }
};
```

儲存後，全站首屏標牌、商品卡片、價目表、套餐立省金額、購物車計算機與 PNG 預約憑證都會自動同步更新，無需逐處修改。
