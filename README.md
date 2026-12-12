# AI 向量助手（Vector AI Assistant）

AI 向量助手是一款 WordPress 外掛（外掛 slug：`wp-seo-vector-importer`），透過 OpenAI 的嵌入（embedding）技術，把站內文章標題與內容轉換為向量資料，並儲存在網站自己的資料庫中。這些向量可用於內容相似度分析、重複文章比對，也可作為後續語意搜尋或相關文章功能的資料基礎。

[外掛主檔](wp-seo-vector-importer.php) 標示版本 **0.2.0**。可先閱讀 [安裝方式](#安裝方式)、[資料隱私與外部服務](#資料隱私與外部服務) 與 [開發與驗證](#開發與驗證)。

## 第一次建立索引

1. 在測試站準備兩篇內容相近的範例文章和一篇無關的文章。文章內容會送到 OpenAI，請使用可對外傳送的測試資料。
2. 從「向量索引」逐篇建立索引，在統計頁確認用量與費用。
3. 執行「重複文章比對」的快速模式，檢查相近文章是否落在同一組。逐篇閱讀候選內容，再決定是否合併。
4. 批次處理前，先備份資料庫並檢查預算設定。

## 功能亮點

### 向量索引

- 使用 OpenAI `text-embedding-3-small` 模型產生文章向量。
- 支援單篇文章更新，也支援批次匯入／更新文章。
- 會依文章標題與內容產生嵌入文字，並將向量、文章網址與分類資訊存入本地資料庫。
- 對長文章提供保守的 token 估算與截斷處理，降低超出模型限制的風險。
- 主介面提供索引狀態、批次進度與錯誤記錄。

### 重複文章比對

- 以餘弦相似度比較已建立索引的文章向量。
- 提供三種模式：
  - **快速模式**：只使用向量相似度，成本最低、速度最快。
  - **智慧模式**：先用較寬鬆的向量閾值預篩選，再以 GPT-4o-mini 確認候選文章。
  - **精準模式**：使用 GPT-4o-mini 做語意分析，準確度較高但 API 成本也較高。
- 可調整相似度閾值，並保留最近的比對紀錄與結果分組。

### Token 使用量與預算控制

- 記錄 embedding 與 GPT 分析的 token 使用量及估算成本。
- 統計頁面可按日、月、年查看歷史趨勢，並可匯出 CSV。
- 可設定每月預算上限，以及是否強制停止超出預算的 API 請求。
- 可清理超過 90 天的使用紀錄。

### 資料庫與遷移

- 預設使用 WordPress 資料庫（`$wpdb`）儲存資料。
- 保留 SQLite 後端以相容舊資料；若伺服器支援 PDO SQLite，可在設定頁切換。
- 偵測到舊版 SQLite 資料時，可在「資料遷移」分頁將向量資料遷移到 WordPress 資料庫。

## 系統需求

外掛標頭目前沒有宣告最低 WordPress 或 PHP 版本；請在受支援的 WordPress 與 PHP 環境中使用，並先於測試站確認相容性。實際使用時需要：

- 有效的 OpenAI API 金鑰
- 使用「智慧模式」或「精準模式」時，API 金鑰需可使用 GPT-4o-mini
- 若要使用 SQLite 相容模式：PHP PDO 與 SQLite 驅動程式
- WordPress 管理員需具備 `manage_options` 權限

## 安裝方式

### 手動安裝

1. 下載或複製此 repository。
2. 將整個目錄放到 WordPress 的 `wp-content/plugins/` 下，例如：
   `wp-content/plugins/vector-SEO/`
3. 確認外掛主檔 `wp-seo-vector-importer.php` 位於該目錄根部。
4. 到 WordPress 後台的「外掛」頁面啟用 **AI 向量助手**。
5. 啟用後，左側選單會出現「AI 向量助手」。

### 壓縮檔安裝

1. 將外掛目錄壓縮為 ZIP，排除 `.git/`、本機資料庫、設定檔與日誌。保留原始的 `data/.htaccess` 和 `data/index.php`。
2. 到 WordPress 後台選擇「外掛」→「安裝外掛」→「上傳外掛」。
3. 上傳 ZIP、安裝並啟用外掛。

## 使用方式

### 1. 設定 OpenAI API 金鑰

1. 前往「AI 向量助手」→「向量索引」。
2. 在 **OpenAI API Settings** 輸入 API 金鑰並儲存。
3. 按 **Validate API Key** 確認金鑰可用。

### 2. 建立文章向量索引

1. 在「向量索引」頁面選擇單篇文章，或使用 **Import/Update All Posts** 批次處理。
2. 批次處理時可依伺服器承受能力調整「API 設定」中的批次處理數量。
3. 若發生錯誤，可在同頁下方的 **Error Log** 查看原因。

### 3. 比對重複文章

1. 先完成文章向量索引。
2. 前往「AI 向量助手」→「重複文章比對」。
3. 設定相似度閾值並選擇比對模式。
4. 按「開始比對」，完成後可查看相似文章分組、開啟原文或進入編輯頁。

### 4. 查看統計與成本控制

1. 前往「AI 向量助手」→「Token 使用統計」查看使用量與成本。
2. 依需要切換日、月、年統計，或匯出 CSV。
3. 在「API 設定」調整 embedding 費率、預算上限與預算限制行為。

## 設定說明

「AI 向量助手」→「API 設定」包含以下主要選項：

| 設定 | 說明 | 預設值 |
| --- | --- | --- |
| Embedding 費率 | 每百萬 token 的美元成本，用於估算統計金額 | `0.15` |
| 批次處理數量 | 向量索引每次 AJAX 請求處理的文章數 | `5` |
| 智慧模式預篩選閾值降低 | 智慧模式中，預篩選閾值比最終閾值降低的幅度 | `0.25` |
| 預設相似度閾值 | 判定文章相似的閾值，範圍 0.5–1.0 | `0.7` |
| 預設比對模型 | 快速、智慧或精準模式 | `vector` |
| 月度預算上限 | 每月 API 成本上限；`0` 表示不限制 | `0` |
| 強制執行預算限制 | 超過預算時停止新的 API 請求 | 關閉 |
| 資料庫類型 | WordPress 資料庫或 SQLite 相容模式 | WordPress 資料庫 |

## 專案結構

```text
vector-SEO/
├── wp-seo-vector-importer.php       # 外掛入口、啟用流程、版本與資料庫類型判斷
├── includes/
│   ├── class-wp-seo-vi-openai-api.php   # OpenAI API、embedding、GPT 比對與用量記錄
│   ├── class-wp-seo-vi-database.php     # SQLite 相容資料層
│   └── class-wp-seo-vi-wp-database.php  # WordPress 資料庫資料層與遷移邏輯
├── admin/
│   ├── class-wp-seo-vi-admin-page.php       # 後台選單、頁面、設定與 AJAX 處理
│   ├── class-wp-seo-vi-posts-list-table.php # 文章列表與索引狀態表格
│   ├── js/
│   │   ├── wp-seo-vi-admin.js               # 向量索引頁互動
│   │   ├── wp-seo-vi-duplicate-check.js     # 重複文章比對頁互動
│   │   ├── wp-seo-vi-settings.js            # 設定頁互動
│   │   └── wp-seo-vi-statistics.js          # 統計圖表與匯出互動
│   └── partials/
│       ├── duplicate-check-page.php         # 重複文章比對頁模板
│       ├── settings-page.php                # API／預算／資料庫設定頁模板
│       └── statistics-page.php              # Token 統計頁模板
├── data/
│   ├── .htaccess                         # 防止直接瀏覽資料目錄
│   └── index.php                         # 防止目錄列表
└── README.md
```

## 資料隱私與外部服務

- 文章標題與內容會傳送給 OpenAI，用於產生 embedding 或進行 GPT 相似度分析；使用前請確認這符合網站與客戶的資料政策。
- 向量、錯誤記錄、token 使用統計與比對結果會儲存在 WordPress 資料庫，或在 SQLite 相容模式下儲存於外掛 `data/` 目錄。
- 統計頁面會從 jsDelivr CDN 載入 Chart.js。
- 此外掛不會把文章內容傳送到開發者伺服器。

## 常見問題

### 一定要使用 GPT-4o-mini 嗎？

不一定。向量索引本身使用 `text-embedding-3-small`；只有在重複文章比對選擇「智慧模式」或「精準模式」時，才會使用 GPT-4o-mini 進一步分析。

### 為什麼重複文章比對按鈕不能按？

此功能需要先有文章向量。請先到「向量索引」頁面完成至少部分文章的索引，再返回「重複文章比對」。

### 相似度閾值要設多少？

預設值是 `0.7`，介面建議範圍為 `0.7–0.8`。閾值越高，判定越嚴格，找到的相似文章通常越少。

### SQLite 與 WordPress 資料庫該選哪一個？

新安裝建議使用 WordPress 資料庫，因為外掛更新時資料較不容易遺失。SQLite 主要保留給舊資料相容；若偵測到舊 SQLite 資料，可在「API 設定」→「資料遷移」分頁遷移向量資料。

### 批次處理卡住或超時怎麼辦？

可降低「API 設定」中的批次處理數量，並在伺服器負載較低時重新執行。若仍有錯誤，請查看「向量索引」頁面的 Error Log。

## 不用呼叫 API 就能驗算的向量範例

固定第一個向量為 `[3, 4]`，長度為 5。依[餘弦相似度的正規化內積公式](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html)，把內積除以兩個向量長度的乘積，就能手算下表。

| 第二個向量 | 計算 | 相似度 |
| --- | --- | --- |
| `[6, 8]` | 50 ÷ (5 × 10) | 1 |
| `[0, 5]` | 20 ÷ (5 × 5) | 0.8 |
| `[4, -3]` | 0 ÷ (5 × 5) | 0 |

[資料庫基底類別](includes/class-wp-seo-vi-database.php)和 [WordPress 實作](includes/class-wp-seo-vi-wp-database.php)的 `calculate_cosine_similarity()` 遇到空陣列、維度不符或零向量也會回傳 `0.0`。若匯入後大量結果為零，建議先確認向量來自相同模型、維度一致且長度大於零，再調整比對門檻。

## 開發與驗證

此 repository 目前沒有自動化測試或套件建置流程。修改 PHP 後，至少可執行語法檢查：

```bash
for f in $(git ls-files '*.php'); do php -l "$f"; done
```

若本機有 Node.js，也可檢查 JavaScript 語法：

```bash
for f in admin/js/*.js; do node --check "$f"; done
```

## 版本資訊

- **0.2.0**：目前外掛標頭宣告版本；包含向量索引、重複文章比對、Token 統計、預算控制與 WordPress 資料庫支援。

## 開發團隊

AI 向量助手由好事發生數位有限公司開發和維護。

- 網站：[https://ohya.co](https://ohya.co)
- 聯絡：gary@ohya.co

## 授權

外掛標頭宣告採用 GPL v2 或更新版本授權；授權條款全文見 [GNU GPL v2](https://www.gnu.org/licenses/gpl-2.0.html)。
