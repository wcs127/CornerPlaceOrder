# 角地方 點餐系統 (CornerPlaceOrder)

專為團體／聚餐點餐設計的純前端點餐網頁系統，提供 **線上 AI 智慧版** 與 **純離線單機版** 兩種使用方式，免後端、免安裝，打開瀏覽器即可開始點餐並匯出整齊的訂單文字。

## 線上使用

- **AI 智慧版（線上版）**：https://wcs127.github.io/CornerPlaceOrder/
- **純離線單機版**：https://wcs127.github.io/CornerPlaceOrder/offline.html

## 版本比較

| 項目 | `index.html`（AI 智慧版） | `offline.html`（純離線單機版） |
| --- | --- | --- |
| 網路需求 | 需連網（載入 React / Tailwind CDN 與 AI 功能） | **完全零 CDN、零外部依賴**，下載單檔即可斷網使用 |
| 多人接力點餐 | 支援 | 支援 |
| 下單日期／用餐日期時間 | 支援 | 支援 |
| 結帳明細預覽、複製與 `.txt` 下載 | 支援 | 支援 |
| Gemini AI 智慧推薦 | 支援（由使用者自行輸入 API Key） | 不含 AI 功能 |

## 主要功能

- **完整菜單瀏覽與點餐**：支援主餐、湯品、麵飯、飲品與甜點等分類選購，並自動即時計算總金額與明細。
- **多人接力點餐**：支援「下一位點餐」快速切換訂購人姓名，方便辦公室、家庭或團隊依序接力點餐並整合為同一份總訂單。
- **日期與時間記錄**：自動帶入系統下單日期，並支援設定用餐日期與時間，一併輸出於訂單明細中。
- **結帳預覽與匯出**：提供結帳確認視窗，可一鍵複製訂單文字（方便貼到 LINE 或群組），或匯出 `.txt` 訂單檔留存。
- **AI 智慧推薦（線上版）**：可於右上角「AI 設定」自行填入 Gemini API Key 與選擇模型，協助推薦餐點搭配。
- **本機資料保存**：訂購人姓名、訂單紀錄、用餐時間與 AI 設定皆儲存於瀏覽器 `localStorage`，重新整理不遺失。

## 本機使用方式

1. 下載或 clone 本專案：
   ```bash
   git clone https://github.com/wcs127/CornerPlaceOrder.git
   cd CornerPlaceOrder
   ```
2. **離線使用**：直接雙擊開啟 `offline.html` 即可在任何瀏覽器使用。
3. **線上版開發／預覽**：直接開啟 `index.html` 或啟動任意靜態伺服器（如 `python3 -m http.server 8080`）。

## 隱私與安全說明

- 本專案為純靜態前端網頁，不設後端伺服器，也不會蒐集或上傳使用者訂單資料。
- 線上版之 Gemini API Key 僅儲存於您本機瀏覽器的 `localStorage`（`corner_gemini_api_key`），**不會硬編碼於原始碼中**，僅在您主動呼叫 AI 功能時直接傳送至 Google Gemini API。

## 檔案結構

```text
CornerPlaceOrder/
├── index.html      # 線上 AI 智慧版（React + Tailwind CDN + Gemini API）
├── offline.html    # 純離線單機版（零外部 CDN，可離線開啟）
├── README.md       # 專案說明文件
├── .gitignore      # Git 忽略規則
└── LICENSE         # MIT 授權條款
```

## 授權

本專案採用 [MIT License](LICENSE) 授權。
