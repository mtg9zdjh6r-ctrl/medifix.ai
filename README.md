# MediFix AI

醫療資訊系統智慧故障排除助手 · 研究原型 v0.3.1

## 目前功能
- 手機、平板、電腦響應式網頁
- 自然語言文字輸入、56 筆自編模擬故障案例（載入外部 JSON 成功時；內建備援 17 筆）
- 瀏覽器端中英文詞彙重疊檢索（本機模式非 Embedding、非生成式 AI；另有選用的後端關鍵字 RAG）
- 顯示最多三筆相似案例、建議排查步驟、相關技術文件連結
- 本機回饋紀錄，不保留原始問題文字，不跨裝置同步

## v0.2 客服工作台
- 預設開啟即時客服；輸入描述或選擇四類快速入口。
- 健保卡機、報表列印、疫苗與 NIIS、健保申報各有規則式分支診斷。
- 白話詢問、工程師提示、回上一題及新通話；本次問答暫存於頁面記憶體，不保存原始描述。
- 保留既有案例搜尋與本機結果紀錄。疫苗系統世代僅為分流紀錄線索，無廠商專用手冊。
- 靜態檢查：四個決策圖節點可達、無循環、所有分支指向有效節點或終點；六個分類測試通過。尚未實際執行瀏覽器及正式環境驗收。
- 未加入生成式 AI、Embedding、RAG 或雲端同步。未公開公司手冊、專有路徑與憑證設定。

## v0.3 本機知識管理
- 新增、編輯、刪除案例；草稿經自我檢核後可啟用本機詞彙檢索，修改後回到草稿。
- 案例保留於目前瀏覽器 localStorage，可匯出 JSON，不會上傳 GitHub、不跨裝置同步，也不是加密資料庫。
- 本機新增案例只參與案例搜尋，未自動建立客服決策樹或更新模型。
- 禁止收錄病患、客戶或公司機密資料。自我檢核不代表正式技術驗證。
- 原始碼已提交，瀏覽器及部署驗收尚待確認。

## v0.3.1 公開知識庫
- data/knowledge.json：37 筆結構化模擬案例，10 類，含唯一 ID、關鍵詞、可能原因、處理步驟、驗證方式、客服詢問、來源及審核狀態。
- 網站載入 JSON 後提供案例搜尋及知識庫瀏覽；載入失敗則保留原先 17 筆備援。既有本機案例保留。
- 37 筆皆未經實務驗證；相關技術文件連結待逐項確認。公司手冊及內部索引未公開。
- 靜態資料檢核通過，5/5 筆預設詞彙檢索測試在前三名命中；這不是獨立研究準確率。尚未執行實際瀏覽器及部署驗收。
- JSON 是公開靜態知識庫，不是多人可寫入的雲端資料庫，也不是向量索引。

## 免費部署
GitHub repository Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save。
等待 GitHub 顯示實際部署網址。也可下載 index.html 並使用瀏覽器開啟。

## 驗收方式
輸入「更改 IP 後 SQL 連線逾時」、「Windows 共用資料夾要求密碼」、「印表機無法列印」，檢查相關案例是否顯示；測試已解決／未解決回饋、紀錄頁及手機排版。此為待執行的驗收清單，非已完成實驗結果。官方文件連結尚待逐項確認。

## 研究路線
1. 建立獨立測試集，比較關鍵字與語意檢索。
2. 增加 Embedding 及真正的 RAG，後端保護 API 金鑰。
3. 加入多輪診斷、案例人工審核與索引更新。
4. 評估檢索命中率、建議正確性、來源支撐及處理時間。

## 安全及限制
僅使用公開及自編模擬資料。禁止輸入病患資訊、帳密、診所識別資訊與公司機密。不得自動修改正式系統。實際操作由授權人員依正式維護流程執行。這不是臨床決策工具，也尚未驗證正式醫療環境適用性。


## v0.4-alpha — optional Cloudflare Workers AI backend (deployment pending)
- Connect this GitHub repository to a Worker named medifix-ai. Root directory: backend. Build command: empty. Deploy command: npx wrangler deploy. The Wrangler file sets AI binding.
- In Worker Settings > Variables and Secrets create a Secret named DEMO_KEY with a unique random value at least 24 characters long. Never commit it, share it, or use an account password/API token. Keep Workers Free plan; capacity and model availability must be tested.
- Open the GitHub Pages AI 診斷測試 tab, enter your own Worker HTTPS URL and DEMO_KEY locally, test /health and a synthetic question. Health is configuration-only. No credentials or query saved by the front-end code.
- Backend snapshots 56 synthetic records, retrieves four by lexical overlap, calls Qwen3-30B, returns selected record IDs. No embedding/vector index yet. Regenerate snapshot if dataset changes. No live deployment or inference verified. No formal rate limiting beyond provider quotas and a private demo secret; do not distribute secret publicly. Never use actual patient/company/customer data.

## 2026-12-12 知識庫更新
- main 分支公開 JSON 與 Worker CASES 均為 56 筆；逐筆比對 ID、標題、分類、關鍵詞、原因、步驟、驗證及客服詢問一致。
- 新增 CLM-07 至 CLM-16：申報行列、全半形、編碼、錯誤碼排查、點數及電子抽審。均為未經院所實測的模擬案例；官方規格及連結仍需逐項確認。
- 本次僅更新文件；未改模型、安全設定或部署。上述舊版段落保留為歷史紀錄。線上 Worker 與 Pages 狀態及推論尚待驗收。
