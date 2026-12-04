# 長青牙醫聯盟｜2026 聖誕星星躲貓貓（網頁互動抽獎遊戲）

- **活動檔期**：2026/12/21 – 2026/12/31（歲末感恩・暖心迎新）
- **玩法特色**：在溫馨手繪聖誕場景中挑戰眼力，找出 5 顆隱藏的幸運星星，集滿後點亮聖誕許願星立即揭曉歲末好禮！
- **技術架構**：純靜態 HTML/CSS/JS（可直接部署 Netlify 免費版）＋ Firebase Cloud Firestore（獨立集合 `star_clinics`，與《聖誕好運派對》的 `clinics` 完全隔離）。

---

## 專案檔案說明

- `index.html`、`css/game.css`、`js/game-app.js`：全螢幕沉浸式手遊前台（支援 `?clinic=分院代碼`）
- `js/lottery-engine.js`：核心防超發抽獎引擎（使用 Firestore `runTransaction` 原子扣庫存、日期鎖、每日上限、防連抽同獎項與自動降級祝福禮）
- `admin/index.html`、`js/admin-app.js`：手機版管理者後台（測試階段快速密碼 `2026`；正式上線可使用 Firebase Auth 帳號登入）
- `firestore.rules`：**雙遊戲合一正式版安全規則**（同時保護《聖誕好運派對》的 `clinics` 與《聖誕星星躲貓貓》的 `star_clinics`）
- `netlify.toml`：Netlify 部署與 `/admin` 路由設定

---

## 正式上線前檢查清單

1. **貼上安全規則**：於 Firebase Console → Firestore Database → Rules，貼上本專案的 `firestore.rules` 並發布（一份規則即可同時支援兩款聖誕遊戲）。
2. **建立管理員帳號**：於 Firebase Console → Authentication 啟用 Email/密碼登入並建立管理員帳號。
3. **重置庫存與關閉測試模式**：進入 `/admin` 確認各分院已關閉「測試模式」，並點選「重置庫存回 66 份」。
4. **下載各分院 QR Code**：於後台建立各分院後，點擊「專屬網址與 QR Code」下載張貼於診所櫃檯。
