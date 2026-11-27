# 📈 投資損益帳本 | Stock P&L Journal

> V2.1 · Progressive Web App (PWA) · 繁體中文 · TWD

手機優先的股票投資損益記錄工具，透過實際交割收付金額計算已實現損益，並整合每月券商手續費折讓。無須登入，支援安裝至手機主畫面及離線使用。

## 主要功能 | Features

- **交易紀錄**：交易日期、股票名稱或代號、買賣別、成交單價、股數、實際收付金額。
- **勾選結算**：同一股票可勾選多筆買賣交易；買賣股數相同才可結算。
- **結算管理**：防止重複結算、取消結算、依日期排序、個股累計損益。
- **券商折讓**：入帳日期、金額、券商或備註，依月份彙整。
- **損益總覽**：股票已實現損益、券商折讓及整體總損益。
- **資料管理**：本機自動儲存、JSON 備份與還原、CSV 匯出。
- **PWA**：手機主畫面安裝、離線快取及新版更新提示（支援的瀏覽器）。

## 股票搜尋 | Symbol Search

- 可輸入 `6202` 或 `盛群`，選取後統一顯示 `6202 盛群`。舊帳本僅在代號或名稱完全且唯一匹配時統一名稱，保留交易 ID、金額及結算關係。
- 連網時優先取得 [TWSE OpenAPI](https://openapi.twse.com.tw/) 與 [TPEx OpenAPI](https://www.tpex.org.tw/openapi/) 公開行情名單；失敗時嘗試 twstock 專案公開 CSV 快照（[來源](https://github.com/mlouielu/twstock/tree/dev/twstock/codes)）。名單可能延遲或缺少停牌／新上市商品，並非即時股價。
- 名單成功載入後保存在本機；初次離線或 API 受限時使用內建常用清單，仍可手動輸入。搜尋字串與投資紀錄不會傳到名單 API。
- 點選「看盤」可開啟 TradingView 外部網站；僅傳遞股票代號，不傳送帳本資料。

## 損益計算 | Calculation

| 日期 | 股票 | 操作 | 單價 | 股數 | 實際收付 (NT$) |
|---|---|---|---:|---:|---:|
| 2026/11/27 | 盛群 | 買進 | 40 | 1,000 | -40,005 |
| 2026/11/28 | 盛群 | 賣出 | 44 | 1,000 | +44,405 |

股票已實現損益 = 44,405 - 40,005 = **+4,400 元**。

假設券商折讓合計 15,000 元，整體總損益 = 4,400 + 15,000 = **+19,400 元**。

以實際收付金額為準，不另外推算手續費與交易稅。尚未結算的交易不列入已實現損益；若折讓已含於實際收付金額，請勿重複計入。結算以整筆交易為單位，部分結算須事先拆分交易及對應金額。

## 安裝與部署 | Installation

1. 將網站檔案上傳至 GitHub Repository 根目錄。
2. 開啟 **Settings → Pages**。
3. 選擇 **Deploy from a branch → main → /(root) → Save**。
4. 部署完成後，以 HTTPS 網址開啟 App。
5. Android Chrome：選單 → 安裝應用程式（或加入主畫面）。
6. iPhone Safari：分享 → 加入主畫面。

須先成功線上載入及完成快取，才能離線使用。直接開啟本機 HTML 可預覽，但不保證 PWA 或本機儲存功能完整可用。

## 資料隱私 | Privacy

- 投資資料保存在使用者瀏覽器的 `localStorage`，不會自動傳送至 GitHub 或券商。
- 多人可使用同一網址，各裝置及瀏覽器儲存空間的帳本彼此獨立。
- 無帳號登入、雲端同步、密碼鎖或資料加密；共用裝置及同來源程式可能存取本機資料。
- 更換裝置、網域或清除瀏覽器網站資料可能導致無法讀取既有帳本。
- 請定期匯出 JSON 備份。**不要將私人 JSON 或 CSV 資料上傳至公開 Repository。**

## 專案結構 | Project Structure

```text
stock-pnl-app/
├── index.html             # App UI and business logic
├── manifest.webmanifest   # PWA manifest
├── sw.js                  # Service worker and offline cache
├── icon-192.png           # App icon (192×192)
├── icon-512.png           # App icon (512×512)
├── README.md              # GitHub documentation
└── README.txt             # Quick start guide
```

## 版本紀錄 | Release History

| Version | Description |
|---|---|
| V2.1 | 修正 iPhone 日期欄位、動態島與鍵盤版面；新增股票代號／名稱搜尋、名單快取、TradingView 連結、舊紀錄同股名稱統一。 |
| V2.0 | 新增版本識別、GitHub README、改善線上頁面更新與離線快取管理、新版提示；保留 V1.0 帳本資料格式。 |
| V1.0 | 初版：交易紀錄、勾選結算、損益統計、券商折讓、備份及 PWA。 |

## 更新方式 | Update

1. 更新前在 App 設定匯出 JSON 備份。
2. 將新版網站檔案覆蓋上傳至原 Repository 的發布分支與目錄。
3. Commit changes 後，GitHub Pages 將自動重新部署。
4. 確認 Actions 部署成功，再連網開啟 App；若仍為舊版，重新載入或關閉後再次開啟。
5. 確認畫面版本與原有資料皆正確。不要為更新而清除網站資料。

V2.1 沿用 V1.0 的 `stock-pnl-journal-v1` 儲存鍵與 `version: 1` 資料格式。程式版本與帳本格式版本分開管理；相同網站來源與儲存環境下可保留原帳本。

## 技術架構 | Technology

HTML5 · CSS3 · Vanilla JavaScript · localStorage · Web App Manifest · Service Worker · GitHub Pages

本工具僅供個人投資紀錄與統計，不提供即時股價、券商串接或投資建議。
