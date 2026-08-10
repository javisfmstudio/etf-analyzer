# PRD: ETF Analyzer — ETF／上市股票投資分析網站

## Meta

| Field | Value |
|---|---|
| ProjectId | etf-analyzer |
| Author | Planner |
| Date | 2026-08-11 |
| Version | 0.1 |
| Gate 1 approver | Foan / Mike |
| Status | Draft |

---

## 0. Context & Investigation

### 0.1 Current state

- 這是 Foan 個人使用的新工具，目前沒有既有系統、資料、帳號或相容性負擔。
- 已知目標是以 ETF 為主、一般上市股票為輔，檢視歷史報酬、配息、估值及風險指標；不是商業產品，也不提供投資建議或交易。
- Brief 未指定首發市場、可接受月費、風險無風險利率、幣別換算及全球資料授權風險容忍度。

### 0.2 Data-source findings and proposed use

截至 2026-08-11，查閱官方文件後的結論如下。這些是產品資料依賴與授權邊界，不是架構設計。

| Provider | Verified coverage / free limit | Reliability and limitations | PRD disposition |
|---|---|---|---|
| Taiwan Stock Exchange (TWSE) OpenAPI | 官方 OpenAPI，包含上市公司基本資料、基金基本資料、股利分派，以及上市個股每日 P/E、殖利率、P/B；另有每日市場資料 | 臺灣上市市場的一手來源。條款禁止未經同意的自動化擷取，但官方 OpenAPI 明示供介接；引用須註明來源並維持資料完整。API 內容或服務可變更，且不保證完全正確 | **首選：臺灣上市商品**。只能使用官方允許的 API／開放資料方式，不以網頁爬取替代 |
| Taipei Exchange (TPEx) OpenAPI | 官方 OpenAPI，涵蓋上櫃／興櫃等商品；含上櫃收盤行情、P/E、殖利率、P/B、基本資料及股利分派 | 臺灣櫃買市場的一手來源；授權及免責邊界與 TWSE 類似，禁止未經同意的自動化擷取 | **首選：臺灣上櫃商品**；只使用官方允許的 API／開放資料方式 |
| U.S. SEC EDGAR APIs | 官方、免 API key；提供公司申報紀錄及標準 XBRL company facts，資料隨申報即時更新；公平存取上限 10 requests/sec，須宣告 User-Agent | 公司基本面的一手申報資料，但不是行情源，也不直接提供可即用的全球 ETF 分析或跨市場一致估值；申報週期不是每日 | **美國股票基本面交叉核對／來源標示候選**，不能單獨完成本產品 |
| Alpha Vantage | 全球股票時序、公司概況、股息、ETF profile/holdings 等；標準免費額度 25 requests/day | 免費 Daily 僅有限輸出；20+ 年 adjusted daily（含 split/dividend events）與部分完整歷史能力標為 Premium。免費方案不足以穩定支援任意 3/5 年日資料分析 | **候選補充源**，不是全球歷史分析的合格免費主來源 |
| EOD Historical Data (EODHD) | 全球股票／ETF EOD；回傳 raw 與 split/dividend-adjusted close；免費方案 20 calls/day、僅近 1 年、personal use | 覆蓋與口徑符合需求，但免費資料長度不符合 3/5 年；30+ 年資料與更多基本面需付費方案 | **若核准付費，優先全球主來源候選**；免費方案只足以試用或 1 年分析 |
| Twelve Data | 文件宣稱 50+ 國、股票及 ETF 歷史時序；free Basic 為 8 credits/min、800/day | Free Basic 條款標示僅 internal non-display testing/evaluation/development，且全球市場多為 trial symbols；ETF metrics、全球 EOD 與 fundamentals 位於較高方案 | **不作正式免費主來源**；展示權及覆蓋不符合目前產品需求 |
| Yahoo Finance | 網站可檢視多數商品的歷史價格、股息及拆股；官方說明稱 CSV 下載需 Gold，且部分商品因授權不能下載 | Yahoo 一般條款禁止未經事前明示許可的自動化資料蒐集；坊間 chart/download endpoints 並非本調研找到的受支持公開 API | **排除自動擷取**；不能因個人使用就假定允許非官方 API／scraping |
| Financial Modeling Prep (FMP) | 常見候選來源 | 本次從環境存取官方 pricing 文件得到 403，無法由一手資料確認現行免費額度、端點權限及展示授權 | **未驗證，不選用**；若後續考慮，必須先完成官方方案與授權查核 |

**Investigation conclusion:** 臺灣市場可優先使用 TWSE／TPEx 官方資料。已查證的免費方案中，沒有一個同時且清楚授權地滿足「全球股票與 ETF、3/5 年 adjusted 日資料、股息、估值、ETF 基本資料及網站展示」。全球範圍必須在 Gate 1 選擇：接受付費資料源、縮小首發範圍／歷史長度，或另行取得明確授權；不得默認以 Yahoo 非官方 API 補洞。

### 0.3 Sources consulted

- TWSE OpenAPI specification: https://openapi.twse.com.tw/v1/swagger.json
- TWSE website terms: https://www.twse.com.tw/zh/terms/use.html
- TPEx OpenAPI specification: https://www.tpex.org.tw/openapi/swagger.json
- TPEx website terms: https://www.tpex.org.tw/web/inc/gtsm_disclaimer.php?l=zh-tw
- SEC EDGAR APIs: https://www.sec.gov/edgar/sec-api-documentation
- SEC automated access FAQ: https://www.sec.gov/about/webmaster-frequently-asked-questions
- Alpha Vantage documentation: https://www.alphavantage.co/documentation/
- Alpha Vantage pricing / standard limit: https://www.alphavantage.co/premium/
- EODHD pricing: https://eodhd.com/pricing
- EODHD EOD historical API documentation: https://eodhd.com/financial-apis/api-for-historical-data-and-volumes
- Twelve Data pricing: https://twelvedata.com/pricing
- Twelve Data documentation: https://twelvedata.com/docs
- Yahoo historical-data help: https://help.yahoo.com/kb/finance-for-web/download-historical-data-yahoo-finance-sln2311.html
- Yahoo general Terms of Service: https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html

## 1. Summary

ETF Analyzer 是供 Foan 個人使用的 ETF／上市股票分析網站，讓他以可追溯的市場資料檢視任意有效期間的報酬、配息、估值與風險指標。產品以資料正確性、計算口徑透明及來源／時點揭露為優先，不提供即時交易、投資推薦或下單能力。

## 2. Problem & Goal

- **Problem:** ETF 與股票資料分散在不同市場及來源，報酬、殖利率與風險指標的口徑也可能不一致，使 Foan 難以快速判斷數字是否可比較、是否受到配息或拆股影響。
- **Goal:** Foan 能選定一個受支援商品與期間，在同一畫面取得來源可追溯、口徑明確且可重算驗證的核心投資指標。

### User stories

- **US-001:** 身為 Foan，我想用代號或名稱找到 ETF／股票，確認市場、幣別與商品類型，避免分析錯誤標的。
- **US-002:** 身為 Foan，我想選任意起訖日或 1/3/5 年快捷期間，查看價格與含息年化報酬，了解配息造成的差異。
- **US-003:** 身為 Foan，我想查看配息殖利率與年度配息趨勢，判斷現金分配的穩定性。
- **US-004:** 身為 Foan，我想在同一口徑下查看估值、最大漲跌、波動率與 Sharpe ratio，理解報酬伴隨的風險。
- **US-005:** 身為 Foan，我想知道每個數字的資料源、資料截至時間、計算口徑與缺漏，避免把過期或不可比資料當成事實。

## 3. Scope

**In scope**

- 搜尋及辨識受支援市場的 ETF 與一般上市股票。
- 單一商品的任意有效期間及 1/3/5 年快捷分析。
- 價格年化報酬、含息年化總報酬、配息殖利率及年度配息趨勢。
- P/E、P/B、最大回撤、最大上漲區間、年化波動率及 Sharpe ratio。
- 價格／總報酬趨勢及計算所用資料的表格化呈現。
- 資料源、原始幣別、實際採用日期、資料截至時間、缺值與口徑揭露。
- 臺灣上市／上櫃 ETF 與股票；全球市場範圍依 Gate 1 的資料方案決策確定。

**Out of scope (Non-Goals)**

- 即時／盤中報價、交易訊號、投資推薦、價格預測、投資組合最佳化或下單。
- 多商品比較、回測策略、持倉／成本／稅務管理及券商帳戶整合。
- 使用者註冊、多人權限、公開分享或商業化。
- 匯率換算、跨幣別績效正規化；所有金額以商品原始交易幣別呈現。
- 新聞、社群情緒、技術指標大全、財報全文分析。
- 未經明確許可的網頁爬取或非官方 API。

## 4. Users

| User | Needs |
|---|---|
| Foan（唯一使用者） | 快速取得可信、透明且可比較的單一 ETF／股票分析資料 |

## 5. User Flows

### UF-001 — 選定商品並完成分析

1. Foan 以代號或名稱搜尋 → 系統列出商品名稱、代號、交易所、幣別及 ETF／股票類型。
2. Foan 選定商品 → 系統顯示商品基本資料、資料可用範圍及資料截至時間；若商品不受支援則說明原因。
3. Foan 選擇 1/3/5 年快捷期間或自訂起訖日 → 系統顯示實際採用的首末交易日；資料不足時不得產生貌似完整的結果。
4. 系統完成計算 → 顯示報酬、配息、估值與風險指標，以及價格／總報酬與配息趨勢。
5. Foan 查看方法與來源 → 系統揭露公式口徑、資料來源、幣別、截至時間及任何缺漏／不可比警告。

## 6. Functional Requirements

### FR-001 — 商品搜尋與辨識
- **Implements:** UF-001 steps 1–2
- **Requirement:** 系統必須讓使用者以代號或名稱搜尋受支援 ETF／上市股票，並用交易所、幣別及商品類型消除同代號歧義。
- **Acceptance criteria:**
  - [ ] 搜尋結果至少顯示名稱、代號、交易所／市場、原始幣別及 ETF／股票類型。
  - [ ] 同代號存在於不同市場時，結果為可區分的獨立商品，不自動猜選。
  - [ ] 無符合或不受支援時，顯示明確狀態，不以其他商品替代。
- **Priority:** Must

### FR-002 — 商品與資料來源資訊
- **Implements:** UF-001 steps 2 and 5
- **Requirement:** 系統必須顯示分析商品的基本資料及本次分析所用資料的可追溯資訊。
- **Acceptance criteria:**
  - [ ] ETF 至少顯示可取得的基金名稱、交易所、幣別及來源所提供的基本欄位；股票至少顯示公司名稱、交易所與幣別。
  - [ ] 每類資料顯示 provider、資料截至日期／時間及原始或衍生值標記。
  - [ ] ETF expense ratio、AUM、持倉或追蹤指數等欄位若來源未提供，標示「資料不可用」，不得填 0 或推測。
- **Priority:** Must

### FR-003 — 分析期間與交易日規則
- **Implements:** UF-001 step 3
- **Requirement:** 系統必須支援 1/3/5 年快捷期間及自訂起訖日，並透明處理非交易日與資料邊界。
- **Acceptance criteria:**
  - [ ] 自訂起日採用起日當天或之後第一個有資料交易日；迄日採用迄日當天或之前最後一個有資料交易日。
  - [ ] 畫面同時顯示使用者選擇日期及實際採用日期。
  - [ ] 實際期間少於 30 個日曆日、缺少首末價格或公司行動調整資訊不可信時，不計算年化／風險指標並說明原因。
- **Priority:** Must

### FR-004 — 年化報酬
- **Implements:** UF-001 step 4
- **Requirement:** 系統必須分別提供價格年化報酬與含現金分配的年化總報酬，並納入拆股等公司行動影響。
- **Acceptance criteria:**
  - [ ] 價格年化報酬依實際首末交易日價格計算：`(期末價格 / 期初價格)^(365.2425 / 實際日曆天數) - 1`。
  - [ ] 年化總報酬以反映拆股及現金分配再投入的總報酬序列計算：`(期末總報酬值 / 期初總報酬值)^(365.2425 / 實際日曆天數) - 1`。
  - [ ] 結果以百分比顯示，並標示「價格報酬」或「含息總報酬」及實際期間。
  - [ ] 使用固定測試序列（含一次配息及一次拆股）重算時，未四捨五入結果與獨立試算差異不超過 0.01 個百分點。
- **Priority:** Must

### FR-005 — 殖利率與配息趨勢
- **Implements:** UF-001 step 4
- **Requirement:** 系統必須顯示現金分配事件、Trailing 12 Months (TTM) 配息殖利率及歷年現金分配趨勢。
- **Acceptance criteria:**
  - [ ] TTM 配息殖利率 = 分析截至日前 365 日內每單位現金分配總額 / 分析截至日收盤價；分子、分母日期及幣別均可見。
  - [ ] 歷年趨勢按曆年顯示每單位現金分配總額與事件次數，並列出各事件日期與金額。
  - [ ] 未滿 365 日資料時，不把部分年度數字標成 TTM；無配息與配息資料缺漏必須是不同狀態。
  - [ ] 若來源區分 return of capital、capital gain distribution 或其他分配類型，必須保留類型；無法區分時標示來源限制。
- **Priority:** Must

### FR-006 — P/E 與 P/B
- **Implements:** UF-001 step 4
- **Requirement:** 系統必須顯示來源提供的 P/E、P/B 及其資料日期／期間口徑，並避免將股票估值與 ETF 投資組合估值誤作同義。
- **Acceptance criteria:**
  - [ ] 股票 P/E、P/B 顯示數值、as-of date 及 provider；負或零盈餘導致 P/E 無意義時顯示 N/A。
  - [ ] ETF P/E、P/B 只有在 provider 提供 ETF portfolio metric 及其口徑時才顯示，並明標「投資組合指標」。
  - [ ] 缺少值、過期值及不適用值分別標示，不以 0 代替。
- **Priority:** Must

### FR-007 — 風險與區間指標
- **Implements:** UF-001 step 4
- **Requirement:** 系統必須在同一分析期間，以含公司行動影響的日總報酬序列計算最大回撤、最大上漲區間、年化波動率及 Sharpe ratio。
- **Acceptance criteria:**
  - [ ] 最大回撤 = 期間內 `總報酬值 / 截至當日歷史最高總報酬值 - 1` 的最小值，並顯示 peak 與 trough 日期。
  - [ ] 最大上漲區間 = 期間內低點在前、高點在後的最大 `高點總報酬值 / 先前最低總報酬值 - 1`，並顯示 low 與 high 日期。
  - [ ] 年化波動率 = 日簡單總報酬率的 sample standard deviation × `sqrt(252)`。
  - [ ] Sharpe ratio = `(日簡單總報酬率平均值 × 252 - 年化無風險利率) / 年化波動率`；MVP 年化無風險利率依 §10 Assumption 為 0%，且畫面明示。
  - [ ] 固定測試序列的四項結果與獨立試算差異不超過 0.01 個百分點（Sharpe ratio 不超過 0.01）。
- **Priority:** Must

### FR-008 — 趨勢呈現與數值明細
- **Implements:** UF-001 step 4
- **Requirement:** 系統必須提供足以理解與核對分析結果的趨勢及數值明細。
- **Acceptance criteria:**
  - [ ] 顯示分析期間的價格／總報酬趨勢及配息事件；使用者可辨識日期與數值。
  - [ ] 顯示所有核心指標的值、單位、分析期間及定義入口。
  - [ ] 表格或明細能查看計算所用交易日資料；缺值不得以連續線或 0 靜默補齊。
- **Priority:** Must

### FR-009 — 缺值、過期與不可比較警告
- **Implements:** UF-001 steps 3–5
- **Requirement:** 系統必須在來源失敗、資料不足、時間點不同或口徑不可比較時阻止誤導性結果。
- **Acceptance criteria:**
  - [ ] 任一指標無法計算時，該指標顯示原因及最後可用資料時間，其他可計算指標仍有清楚狀態。
  - [ ] 行情與估值 as-of date 不同時，各自顯示日期，不暗示為同一時間快照。
  - [ ] 上游資料更新超過 NFR-002 的新鮮度目標時顯示 stale warning。
  - [ ] 來源間對同一公司行動或分配事件衝突時，受影響的總報酬指標不發布為正常值，並顯示待核對狀態。
- **Priority:** Must

### FR-010 — 方法與免責揭露
- **Implements:** UF-001 step 5
- **Requirement:** 系統必須讓使用者在分析畫面查看各指標定義、假設、資料限制及非投資建議聲明。
- **Acceptance criteria:**
  - [ ] FR-004 至 FR-007 每個指標均有可見定義及主要假設。
  - [ ] 畫面明示資料僅供研究參考、不保證完整正確且不構成投資建議。
  - [ ] 資料引用保留 provider attribution，且不改寫原始資料含義。
- **Priority:** Must

## 7. Non-Functional Requirements

| ID | Category | Requirement (measurable) |
|---|---|---|
| NFR-001 | Performance | 在上游可用且資料已存在的情況下，95% 單一商品分析於 3 秒內呈現；首次取得資料的 95% 請求於 10 秒內呈現結果或明確處理狀態。 |
| NFR-002 | Data freshness | EOD 行情須在上游發布後 24 小時內可用；估值／基本資料保留 provider 的原始 as-of date。每次分析都顯示資料截至時間；超過目標即標示 stale。 |
| NFR-003 | Calculation accuracy | 對 Gate 1 核准的金標測試資料，FR-004、FR-005、FR-007 的未四捨五入結果須符合各 FR 容差；不得先用畫面四捨五入值進行後續計算。 |
| NFR-004 | Data integrity | 100% 顯示中的衍生指標可追溯至商品、provider、原始幣別、分析期間及資料版本／截至時間；缺值與 0 不得混用。 |
| NFR-005 | Security | 僅授權使用者可進入網站；任何 provider credential 不得出現在使用者可見頁面、錯誤訊息或可下載分析資料中。 |
| NFR-006 | Licensing | 只可使用允許本產品使用方式與展示方式的資料；不得以未受支持 endpoint 或 scraping 規避方案、額度或展示限制。 |

## 8. Constraints & Dependencies

- **Hard constraints:** 個人、非商業使用；ETF 優先；首發不提供即時行情、交易或投資建議。
- **Hard constraints:** 資料來源必須有可查核的來源及使用權；「免費」不能取代授權確認。
- **Hard constraints:** 臺灣資料引用須遵守 TWSE／TPEx 的 attribution、完整性及允許介接方式。
- **Dependency:** TWSE／TPEx 官方 OpenAPI 的可用性、欄位及使用條款。
- **Dependency:** 全球市場範圍取決於 Foan/Mike 對付費、首發縮限或另行授權的 Gate 1 決策。
- **Dependency:** 歷史總報酬正確性取決於可靠的拆股及現金分配資料；缺少時必須降級為不可計算，不得猜測。
- **Dependency:** SEC 僅補充美國申報基本面，且受 10 requests/sec 公平存取規則與申報週期限制。

## 9. Success Metrics

- 核准的金標樣本（至少涵蓋股票、配息 ETF、拆股事件、無配息及負盈餘）核心計算驗收通過率 100%。
- 受支援商品的分析頁面中，provider、as-of time、幣別及計算期間揭露率 100%。
- 資料不足或衝突的金標案例中，誤顯示正常核心指標的件數為 0。
- Foan 對首發受支援樣本完成「搜尋 → 選期 → 查看核心指標與來源」的任務成功率 100%。

## 10. Open Questions & Assumptions

- **Open question — Gate 1 / Foan or Mike:** 全球市場是否核准付費資料源？若不付費，應選擇 (a) 首發只做臺灣，或 (b) 全球僅做近 1 年且承認無法滿足原 Brief 的 3/5 年範例。不得默認使用 Yahoo 非官方 API。
- **Open question — Gate 1 / Foan or Mike:** 「全球」首發實際包含哪些市場（僅美國、主要交易所，或所有 provider 支援市場）？此答案決定可驗收商品清單。
- **Open question — Gate 1 / Foan or Mike:** ETF 基本資料除了名稱／市場／幣別，是否 Must 包含 expense ratio、AUM、追蹤指數與 holdings？免費官方臺灣資料與各全球方案的欄位並不一致。
- **Open question — Gate 1 / Foan or Mike:** Sharpe ratio 是否接受 MVP 年化無風險利率 0%，或須指定可追溯的基準利率與幣別規則？
- **Open question — Gate 1 / Foan or Mike:** 是否接受「最大漲幅」定義為 FR-007 的最大上漲區間（先低後高）？若期待單日最大漲幅或相對期初漲幅，需更改驗收口徑。
- **Assumption:** 年化報酬同時顯示價格及含息總報酬；含息總報酬假設現金分配再投入。這是為避免高配息商品只看價格而失真。
- **Assumption:** 波動率與 Sharpe ratio 採 252 交易日，MVP Sharpe 的年化無風險利率為 0%，直到 Gate 1 另有決定。
- **Assumption:** 自訂期間少於 30 日不年化，以避免極短期間的年化數字造成誤解。
- **Assumption:** 首發為單一授權使用者 Foan，不需要公開註冊或多人協作。
- **Assumption:** 所有價格與配息保留商品原始交易幣別，不做 FX 換算。
