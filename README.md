# Suvi Sung｜Software Engineer Notebook（手繪筆記本 RWD 履歷網頁）

這是一份專為 **Suvi Sung** 打造的行動版優先（Mobile-First）響應式一頁式個人履歷網頁，以**手繪筆記本風格**呈現跨領域軟體工程師經歷（Unity 遊戲前端與 .NET 金融資訊系統），並記錄向 **Python 工程師**與 **AI 應用工程師**轉型的學習與職涯方向。

全站採用原生 JavaScript 搭配 Tailwind CSS 建構，無需額外前端框架或外部互動函式庫，並內建 **SEO / GEO / AEO** 結構化標記與 **Google Apps Script（GAS）** 聯絡表單寫入功能。

---

## ✨ 專案亮點與功能特色

### 1. 手繪筆記本視覺設計
- 融合筆記本橫線、左側紅線與方格紙張底紋，搭配半透明和紙膠帶（Washi Tape）、不規則手繪邊框（`sketch-card` / `sketch-pill`）與螢光筆劃線效果。
- 主視覺採用拍立得造型個人形象照與姓名、職涯定位副標並排呈現，並提供 **Instagram** 與 **LinkedIn** 社群貼紙按鈕。
- 支援深淺色模式切換（自動記憶 `localStorage` 偏好，未設定時跟隨系統偏好）與頂部閱讀進度條。

### 2. 行動版優先的 RWD 與原生 JS 互動
- 針對手機、平板與桌機進行響應式排版，頂部右上角集中提供區塊快速跳轉、一頁式「與我聯絡」按鈕、背景音樂開關、深淺色切換與行動版摺疊選單。
- 「職責貢獻」區塊提供原生 JavaScript 分類篩選（`全部筆記`、`系統開發`、`排查與文件`）。
- 支援背景音樂一鍵播放／暫停與循環播放。

### 3. SEO / GEO / AEO 搜尋與 AI 引擎最佳化
| 優化維度 | 實作重點 | 預期效益 |
| :--- | :--- | :--- |
| **SEO** | 配置語意化 `meta description`、`keywords`、`robots`、Open Graph（`profile`）與 Twitter Card | 提升搜尋結果摘要呈現與社群分享預覽品質 |
| **GEO** | 於 `<head>` 嵌入符合 Schema.org 規範的 `JSON-LD`（`ProfilePage`、`Person`、`alumniOf`、`knowsAbout`、`sameAs`） | 協助生成式 AI 搜尋引擎準確識別人物背景、學歷、技術與外部連結 |
| **AEO** | 提供 `FAQPage` 結構化標記與頁面內「履歷重點問答」摺疊卡片 | 方便搜尋引擎摘要與問答引擎直接擷取核心問答 |

### 4. 一頁式聯絡表單與 Google 試算表串接
- 點擊右上角「與我聯絡」會直接在同頁平滑捲動並聚焦至「您的稱呼」欄位，不另開新視窗。
- 表單內建欄位驗證與「複製留言內容」功能；送出後僅傳送並寫入綁定的 Google 試算表 **「聯絡留言」** 工作表，不在網頁前端留存或顯示訪客留言。
- 前端採用 `mode: 'no-cors'` 與 `Content-Type: 'text/plain;charset=utf-8'` 呼叫 GAS Web App，避免跨域預檢（CORS Preflight）阻擋；後端 `Code.gs` 加上 `/** @OnlyCurrentDoc */` 最小權限宣告與 `LockService` 防併發鎖定。

---

## 📁 檔案結構

```text
.
├── index.html   # 單一檔案一頁式履歷網頁（HTML、樣式、SEO/GEO/AEO JSON-LD 與原生 JS）
├── Code.gs      # Google Apps Script 後端腳本（接收 POST 並寫入「聯絡留言」工作表）
└── README.md    # 專案說明文件
```

---

## 🚀 部署與設定步驟

### 步驟一：設定 Google Apps Script 與 Google 試算表
1. 開啟您的目標 Google 試算表，點選上方選單 **擴充功能 > Apps Script**。
2. 將 `Code.gs` 的程式碼貼入編輯器並儲存（檔案開頭已宣告 `/** @OnlyCurrentDoc */`，將權限限制在當前試算表）。
3. 點選右上角 **部署 > 新增部署作業**，類型選擇 **網頁應用程式**：
   - **執行身分**：選擇 **我**
   - **誰可以存取**：選擇 **所有人**
4. 完成授權後，複製產生的 `https://script.google.com/macros/s/.../exec` 網址。
5. 確認 `index.html` 中 `setupContactForm()` 的 `GAS_WEB_APP_URL` 已填入該 `/exec` 網址。

> **注意**：每次修改 `Code.gs` 後，請務必儲存並在 **部署 > 管理部署作業** 建立「新增版本」更新部署，變更才會生效。

### 步驟二：發布至 GitHub Pages
1. 將 `index.html` 與 `README.md` 推送至 GitHub Public Repository 的預設分支（例如 `main`）。
2. 前往 GitHub 儲存庫的 **Settings > Pages**。
3. 在 **Build and deployment** 中，將 **Source** 設為 **Deploy from a branch**，**Branch** 選擇 `main` 與 `/ (root)`，儲存後即可透過 GitHub Pages 網址瀏覽。

---

## 🔒 公開儲存庫（Public Repo）安全提醒

- **避免公開敏感資訊**：放在 Public Repository 時，請勿在程式碼或文件中寫入私人信箱、手機號碼、API 金鑰或機密憑證。
- **控管試算表權限**：聯絡表單資料會直接寫入您的 Google 試算表，請妥善管理該試算表的共用權限，避免設為公開可讀。
- **維護外部資源連結**：網頁中的形象照、背景音樂與社群連結皆為外部網址，若未來有更換需求，請同步更新 `index.html` 與 `og:image` / `twitter:image` / `sameAs` 內容。

---

## 👤 關於作者

**Suvi Sung**｜Software Engineer（C# · .NET · Unity · Transitioning into Python & AI Development）

- **學歷與經歷**：畢業於世新大學資訊管理學系，具近 5 年遊戲開發與金融資訊系統實務經驗，現正進修 Python 與商用 AI 課程。
- **Instagram**：[@fishgo777](https://www.instagram.com/fishgo777/)
- **LinkedIn**：[suvi-sung-516454437](https://www.linkedin.com/in/suvi-sung-516454437/)
