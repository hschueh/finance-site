# 週報 2026-11-21 — 從「人」到「帳」：NVDA 的問題換了類別；收租部位被產業級崩跌全面打穿

> 資料截至：美股、台股皆為 **11/20（五）收盤**。選擇權資料抓取於 11/21（六），週末報價價差偏寬，見第 7 節的修正說明。
> 非投資建議。
> **利益揭露：** 本報告由 Anthropic 的 Claude 協助撰寫。文中提到 Anthropic IPO 只作為市場事件描述，不對 ANT 做任何投資判斷。

---

## 0. 三個結論

1. **NVDA 的問題從「人」變成「帳」，這是類別上的改變。** 11/17 財報 beat-and-raise（營收 $115.8B vs 共識 ~$109B；Q4 指引 $130B ±3%，不含中國資料中心），盤後 +3%。但 11/20 Reuters 報導 **SEC 正在調查 NVDA 的會計**，當天 −14%、週跌 22.9%，收 $125.53。上週的結論是「市場賣的是人，不是需求」——key-man 風險只影響**本益比該打幾折**；會計調查影響的是**盈餘數字本身可不可信**。在調查內容明朗前，量化表上 7.6x 的 Fwd P/E 不能當作一個資料點。
2. **這週的崩跌不是利率造成的。** 10Y 一週**下跌** 23bp（5.15% → 4.92%），股市卻是 2020 年 3 月以來最慘的一週：S&P −8.6% 進入修正、Nasdaq −10.0% 全年轉負、VIX 35.89。上週說「利率軸線回來了」，這週利率往有利的方向走，股價照跌——驅動因子是 **AI 專屬**的：NVDA 會計、CoreWeave CDS 升到 1,232bp、Anthropic $81B IPO 抽走資金、Trump 揚言對海外資料中心課「巨額稅」。只有必需消費收紅；國防（−3～−6%）和醫療（ABBV −3.0%、LLY −6.7%）是覆蓋池裡唯一守得住的。
3. **收租：三批 20 筆 Sell Put 有 13 筆價內。** 10/23 那批 6 檔在 11/20 到期**全部價內**（WDC、MU、CRM、SNOW、PL、3026）。11/15 刻意用 🅿 AI 電力（BE、CEG）分散，結果 BE −25.8%、CEG −15.1%，**AI 電力就是 AI**。另外，上週當作「唯一不帶財報的 💰」推薦的 **ALKS，💰 是週末報價價差造成的假訊號**——本週已修正工具（第 7 節）。本週新增候選只有兩檔，而且都跟 AI 無關。

---

## 1. 宏觀

| 指標 | 11/20 收 | 週變化 | 解讀 |
|---|---:|---:|---|
| S&P 500 | 6,910.39 | **−8.6%** | 連 7 跌，進入修正；週五 −3.7% |
| Nasdaq | 22,617.73 | **−10.0%** | 週五 −5.3%，2026 年漲幅歸零；Nasdaq-100 盤中觸及熊市 |
| Dow | 48,147 | −8.0% | 2020 年 3 月以來最差的一週 |
| SOX | — | 距高點約 −30% | |
| VIX | **35.89** | 19.30 → 35.89 | 恐慌區 |
| 10Y | **4.92%** | **−23bp** | 避險買盤；**股債同向是 AI 專屬賣壓的特徵** |
| 12 月升息機率 | 25bp ~90%、50bp ~10% | 跟上週差不多 | Waller 仍主張 50bp；Williams、Bessent 反對大幅升息 |
| CRWV 5Y CDS | **1,232bp** | 11/6 的 1,155 → 1,232 | 隱含 5 年違約機率 > 65%（模型估計） |
| 加權指數 | **36,033** | **−17.49%** | 35 年來最慘的單週；國安基金證實進場 |

**一週時間線：**

| 日期 | 事件 |
|---|---|
| 11/16（一） | 台股 −6.03%（上週報告已涵蓋） |
| 11/17（二）盤後 | NVDA 財報 beat-and-raise，盤後 +3% |
| 11/18（三） | CNBC：CRWV CDS 1,100–1,200bp，2031 年到期債殖利率接近 16%；Tuttle、Defiance 申請「做多 AI 信用風險」的 CDS ETF |
| 11/19（四） | 台股 −4.40%（−1,768 點，跌破年線，矽光子先跌）；**Anthropic 掛牌**（承銷價 $83、開 $111.50、收 $97.17，募資約 $81B，史上最大 IPO）；Commerce 新規生效：先進晶片出貨到「服務中國等關注國家總部企業」的海外資料中心需要許可證；美股收盤 S&P、Dow 進入修正 |
| 11/20（五） | 台股 −6.23%（−2,394 點，收 36,033）；**Reuters：SEC 調查 NVDA 會計** → NVDA −14%；Trump 揚言對「在海外蓋資料中心的美國公司」課「巨額稅」（GOOGL −3%、AMZN −4%）；ANT 盤中跌約 10% |

**台股細節：** 週五上市櫃 65 家漲、1,873 家跌。三大法人週五賣超 522 億，外資連 5 賣但賣超收斂到百億以下（94 億）。**融資單日大減 637 億創紀錄**——上週寫「融資尚未洗完（11/4 仍有 5,969 億）」，這週是真的在洗。金管會限空令 2.0（11/20 起，再加碼 11/23 起禁平盤以下放空），國安基金 11/21（六）罕見在假日發聲，證實已進場，但沒有公布金額。值得注意的是，**外資在大跌中逆勢買記憶體**（南亞科、華邦電、群聯、旺宏），但承接沒有止住跌勢：南亞科 11/18 → 11/20 仍跌 18.6%。

---

## 2. 本週主題

### 2.1 NVDA：數字很好，但數字本身現在被打了問號

**財報（11/17，fiscal Q3 FY27）：**

| 項目 | 實際 | 預期 / 備註 |
|---|---|---|
| 營收 | **$115.8B**（+103% YoY） | 共識 ~$108.9B |
| EPS | $2.68 | 共識 $2.47–2.48 |
| 資料中心 | $107.6B | |
| Q4 營收指引 | **$130.0B ±3%**（多一週，不含中國資料中心運算） | |
| Q4 毛利率 | 71–72% | Q3 約 74%；記憶體漲價高於預期 |
| 中國 Hopper | ~$2.3B | |

**代理 CEO Kress 的兩句話，比數字更重要：**

1. 指引「考慮了資料中心是否完工、終端需求的強度與持續性，以及**客戶取得資金的能力**」。
2. 公司會「嚴格評估未來的投資、承諾與**擔保**」，並「謹慎配置資本」。

這兩句話把 11/07 提出的「客戶的錢從哪來」軸線**直接寫進了 NVDA 自己的指引**。NVDA 過去對 neocloud 的支持（容量承諾、擔保）是需求的一部分；現在管理層主動說要收緊——同一週 CRWV 的 CDS 又升 77bp 到 1,232bp。**需求遠大於供給（Kress 原話）跟客戶付不付得起錢，是兩件不同的事。**

**SEC 會計調查（11/20，Reuters，引述兩位知情人士）：** 具體調查哪個科目目前沒有公開。有報導提到 NVDA 去年把地區營收的認列方式從「帳單地址」改成「客戶總部所在地」，但**沒有證據顯示這是調查標的**。調查不等於有違法，也可能不了了之。NVDA 過去有兩次 SEC 和解：2003 年的會計案、2022 年加密貨幣營收揭露不足（罰款 $5.5M）。

**分析師（財報後）：** 多數維持買進但下修目標價——Piper $300 → $230（Buy）、UBS $240 → $220、MS $300 → $260、Evercore $186 → $184（Hold，理由是 CEO 不確定性 + 內外部調查）；William Blair 降到 Market Perform。偏多的有 Wedbush（$275 → $293）、JPM（$215 → $230）、Rosenblatt（$300）。董事會表示**不考慮讓黃仁勳回任**（請願書超過 19 萬人連署，黃仁勳本人 11/17 表示願意回來）。

**我們的判讀：**
- 上週把 NVDA 的風險定義為 key-man + 出口管制，兩者都只影響 multiple。**會計調查是不同類別的風險**：它質疑的是四道檢查裡所有「數字」的可信度——法說指引、管理層達標紀錄，都建立在財報數字可信的前提上。
- 這不改變賽道判斷（AI 加速運算的需求端沒有人下修），**所以不移出覆蓋池**；但在調查範圍明朗前，NVDA 的四道檢查**無法完成**，因此**不列入收租**、不建議當作「被指派也願意長抱」的名字。

### 2.2 不是利率：股債同向下跌，AI 專屬風險定價

上週的四條軸線（存續期間／客戶的錢從哪來／公司自己的現金流／蓋不蓋得出來），本週的表現：

| 軸線 | 本週訊號 | 方向 |
|---|---|---|
| 存續期間（利率） | 10Y −23bp，但長存續期間的 SaaS 照跌（NET −10.1%、DDOG −14.5%） | **不是主因** |
| 客戶的錢從哪來 | CRWV CDS 1,232bp；NVDA 指引明講「客戶取得資金的能力」；CDS ETF 申請 | **惡化** |
| 公司自己的現金流 | Anthropic 一次募 $81B，市場多了一個大型 AI 標的可以買（股票供給） | 中性偏空 |
| 蓋不蓋得出來 | Trump 揚言課海外資料中心稅、Commerce 許可證新規、Texas 1/19 交接 | **政策不確定性升高** |

**怎麼看 Trump 的「海外資料中心稅」：** 沒有稅率、沒有生效日、沒有點名公司，而且課稅權在國會。直接衝擊是 GOOGL（芬蘭 $15B 計畫）、AMZN。**如果真的實施，邏輯上反而有利美國本土電力**（Trump 點名 West Virginia）——但本週 power 群組平均跌 20%，市場現在不做這種二階推論。

**Fed：** 12 月升 25bp 的機率約 90%、50bp 約 10%。避險買盤把 10Y 壓回 4.92%，但 Fed 的通膨問題沒有解決。**如果 12/9 FOMC 升息、同時 AI 信用繼續惡化，兩條軸線會在 12 月疊加**——這是下一個尾部風險。

### 2.3 Anthropic IPO（只描述事件）

承銷價 $83（高於原訂區間 $70–78），發行 9.8 億股，募資約 $81.3B，11/19 開 $111.50、收 $97.17（+17%），11/20 盤中跌約 10%。CNBC 把它列為本週賣壓五大原因之一，主要的傳導機制是**資金排擠**——機構為了申購而減碼其他 AI 部位。依揭露原則，本報告不做進一步評論。

### 2.4 台股：35 年最慘的一週，但基本面數字沒有變

- 台積電 10 月營收 YoY +59.7% 創新高（上週）；TrendForce Q4 DRAM 合約 +10–15%、NAND +15–20% 的預估沒有變；環球晶 11/3 法說說 2027 年供需比今年更緊。
- **基本面沒變、股價 −17.5% 的原因是部位：** 期貨淨空（上週 > 10 萬口）+ 融資斷頭（單日 −637 億）+ 主動式 ETF 贖回 + 美股 AI 崩跌傳導。
- 本週覆蓋池台股 33 檔：**被動元件（−28～−37%）、ABF（−24～−36%）、矽晶圓（−28～−37%）跌最重**——都是本益比最低、融資比重最高的族群。2382（−8.9%）、2317（−12.9%）、2330（−14.9%）相對抗跌。

---

## 3. 財報與事件

| 公司 | 重點 | 判讀 |
|---|---|---|
| **NVDA** | 見 2.1 | 數字 beat-and-raise；會計調查是新的、不同類別的風險 |
| **CRWV** | 週跌約 26%（11/13 → 11/20）；CDS 1,232bp | 上週的「鬆一口氣」只撐了五天 |
| **MU** | 週跌 23.6%（$594.51） | 外資在台股逆勢買記憶體，美股沒人接；⚠ 12 月中財報 |
| **INTU** | 下修 FY27 營收指引 → −10% | SaaS 的「AI 吃掉軟體」論點又多一個例子 |
| **FSLR** | 本週 −19.7%，上週 −14.8% | **上週未查證的原因找到了**：Q3 營收 $1.23B（−23% YoY）、**下修 2026 年指引**、模組出貨減少；UBS 目標價 $330 → $295；再加上利率敏感 |
| **ANT（Anthropic）** | 11/19 掛牌 | 見 2.3 |

---

## 4. 各產業簡評（5 日漲跌，11/13 → 11/20）

| 群組 | 本週 | 一句話 |
|---|---|---|
| bigtech | AAPL −3.8%、MSFT −7.3%、GOOGL −10.3%、META −12.6%、AMD −20.5%、**NVDA −22.9%** | 上週還在「NVDA 換 AMD」，這週全部一起跌 |
| ram | MU −23.6%、WDC −11.7%、2408 −29.8%、2344 −27.3%、3260 −22.0% | 合約價預估沒變，跌的是部位 |
| tw | 2382 −8.9%、2317 −12.9%、2330 −14.9%、6669 −19.0%、2303 −20.9%、3711 −23.6%、2308 −27.4% | 組裝廠相對抗跌（本來就跌過了） |
| abf | 3044 −24.5%、3037 −31.6%、8046 −35.6%、SMCI −19.4% | 漲價邏輯不變，融資清洗最重的族群之一 |
| aiinfra | ANET −15.0%、VRT −17.7%、DELL −19.3% | DELL 11/24 財報是本週最重要的需求端數據 |
| saas | PANW +6.5%、OKTA +4.7%、CRWD +1.2%、PCTY −2.7%、PAYC −2.9%、NET −10.1%、SNOW −12.4%、NOW −14.3%、DDOG −14.5%、PLTR −14.6%、CRM −17.1% | **資安和 HCM 撐住**，AI 相關／消費型的軟體跌 |
| optics | FN −13.1%、COHR −14.2%、LITE −22.8%、3008 −30.9%、AAOI −34.0% | 台股矽光子 11/19 帶頭跌 |
| power | VST −13.4%、CEG −15.1%、OKLO −17.0%、FSLR −19.7%、BE −25.8%、SMR −27.9% | AI 電力 = AI；FSLR 另有指引下修 |
| leo | RKLB −26.2%、PL −23.8%、ASTS −28.6%、LUNR −32.5% | 高 beta 題材股全面重挫 |
| defense | NOC −2.9%、RTX −3.9%、LMT −5.1%、GD −6.0% | **覆蓋池裡最抗跌的群組** |
| defsemi | MCHP −10.1%、MTSI −16.0% | |
| passives | 2327 −28.0%、2472 −30.7%、2492 −34.4%、6173 −36.6%、3026 −36.7% | 全週最重災區 |
| siwafer | 5483 −28.0%、6488 −29.9%、3016 −30.6%、6182 −31.6%、3532 −36.8% | 基本面複查見第 8 節 |
| health | LNTH +0.5%、PGNY −1.3%、ABBV −3.0%、ALKS −4.4%、LLY −6.7% | **跟 AI 無關的論點被驗證** |
| fins | MORN −5.7%、OWL −9.7%、HOOD −20.2% | HOOD 是 beta |
| aiapps | UBER −8.9%、APP −14.9% | |

**10/23 和 11/15 兩次加醫療的理由（「需求驅動跟 AI capex 無關」）本週被驗證了：** 美股覆蓋池 AI 群組平均跌 15–25%，health 平均跌 3%。

---

## 5. QM 掃描

- 全市場 8,587 檔 → Stage 1：**976**（上週 1,024）→ Stage 2：**7**（上週 27）。
- 觀察名單 **21 檔（低於 25 檔門檻）**：本週的群聚是雜訊，不作解讀。
- **觸發：** 只有 COLM（73.73 → 74.99）。
- **踢出 30 檔：** 觸發後跌破 20DMA 的有 VRSN、RUSHB、**ABBV**；破線的有 **LLY**、WCN、FTV、ALLE、ULTA、CPRI、AMTB、ESQ、EGBN、CART、GIB、WIT、BMBL；held 畢業的有 NET、ABNB、TMDX、FROG、ETON、CYRX、FLGT、IRWD、HNST、SGRY、DGX；EP 回補的有 POAS、NMAX、4533.TWO。
- **新增：** XERS、TGLS、KNSL（突破）；GAP、GLOB、CAPR、MEDS（EP）。全部是非 AI、小型股或保險。

**跟覆蓋池交叉比對：**

1. **ABBV、LLY 被 QM 踢出，但不移除。** 兩檔加入覆蓋池的理由是「跟 AI 不相關」，而這週正好證明了這點（−3.0%、−6.7% vs AI 群組 −15～−25%）。依規則，QM 破線不是移除理由。
2. **金融 3 檔（AXS、EG、KNSL，全是保險）、零售 3 檔**：觀察名單只有 21 檔，依 9/24 規則不解讀。
3. **AI 供應鏈、半導體、台股：0 檔。** 連續第二週掛零，而且這次連觀察名單裡的 4533.TWO 都回補了。

---

## 6. 量化排序（`analyze.sh all`，0 錯誤）

> ⚠ 量化分數用的是落後的基本面（EPS beats、營收 YoY、Fwd P/E），**看不到本週的崩跌，也看不到會計調查**。分數高 ≠ 本週該買。

**前段（BUY ≥ 45%）：**

| 代號 | 分數 | 營收 YoY | Fwd P/E | 本週 5d | 備註 |
|---|---:|---:|---:|---:|---|
| 3711.TW | 54% | +44.8% | 13.6x | −23.6% | 見下方 |
| 3037.TW | 53% | +54.9% | 12.3x | −31.6% | 見下方 |
| FSLR | 52% | −22.8% | 5.9x | −19.7% | **量化和基本面矛盾**：分數來自 EPS beat + 低本益比，但公司剛下修指引 |
| CEG | 52% | +45.4% | 17.7x | −15.1% | 上週已檢查：指引上修、8.5GW 合約，新合約 2028 才貢獻 |
| CRM | 51% | +10.8% | 11.3x | −17.1% | ⚠ 12/2 財報；Agentforce + Data 360 ARR ~$3.9B（+210%）vs 席次壓縮的空方論點 |
| 6669.TW | 50% | +62.9% | 6.8x | −19.0% | |
| DELL | 48% | +57.7% | 9.1x | −19.3% | ⚠ 11/24 財報 |
| NVDA | 48% | +103.2% | 7.6x | −22.9% | **SEC 會計調查——這個 Fwd P/E 暫時不可信** |
| VRT | 48% | +61.2% | 16.8x | −17.7% | |

**前五名 BUY 的質化檢查：**

- **3711 日月光投控：** Q3 營收 2,442 億（QoQ +28%、YoY +45%）、EPS 6.13 元；2026 年先進封裝（LEAP）營收上修到 > $4B、**2027 年翻倍**；2026 年資本支出上修到約 $11.5B（逾六成用在先進封裝）；CPO Q4 量產，2027 年貢獻 > $5 億。**管理層今年連續上修 LEAP 目標**（4 月 $3.2B → $3.5B → 10 月 > $4B），歸類為保守型。風險在 capex——如果 AI 週期轉向，$11.5B 的產能會變成折舊負擔。
- **3037 欣興：** Q3 核心營業利益優於高盛和彭博共識（高盛仍維持「中立」），毛利率創新高；ABF 稼動率 > 90%，ABF 佔營收 52%；**新增約 509 億長交期設備預訂單**。風險同上，而且載板是 AI 供應鏈裡資本密集度最高的一環。
- **FSLR：** 量化 52% BUY 跟基本面方向相反。Q3 營收 −23%、2026 年指引下修、模組出貨減少。**不建議以量化分數為依據。**
- **CEG、CRM：** 見上表。

**後段：** GOOGL 0%、3008 1%、5483 1%、2308 3%、HOOD 4%、6488 4%、META 7%、2472 7%。

---

## 💵 選擇權收租候選

> 篩選邏輯：量化分數 × 年化權利金殖利率（30Δ，到期日 2026-12-18，27 天）。
> 只列「看好、且波動大到權利金值得收」的名字。非投資建議。
> 美股全部 `SRC = IV`，唯一例外是 ALKS 改成 `HV*`（修正後，見下方）；台股是 HV20 估計值。

### 先檢討：三批部位現在在哪

**10/23 候選（11/20 到期）——全部價內，視同被指派：**

| 代號 | 履約價 | 11/20 收 | 距履約價 | 結果 |
|---|---:|---:|---:|---|
| WDC | 320 | 261.11 | −18.4% | 🔴 指派 |
| MU | 820 | 594.51 | −27.5% | 🔴 指派 |
| CRM | 240 | 180.62 | −24.7% | 🔴 指派 |
| SNOW | 310 | 254.82 | −17.8% | 🔴 指派 |
| PL | 12 | 10.53 | −12.3% | 🔴 指派（上週還有 15% 緩衝） |
| 3026.TW | 690 | 324 | −53.0% | 🔴（理論值） |

**11/07 候選（12/4 到期）：** ANET 160（+4.8%）、COHR 175（+7.0%）、WDC 245（+6.6%）、AMD 415（+2.3%）、NET 250（+10.0%）、ALKS 42.8（+5.0%）仍價外；**MU 630（−5.6%）、3037 666（−19.4%）價內**。

**11/15 候選（12/18 到期）：** ALKS 44（+2.1%）價外；**DDOG 170（−7.4%）、COHR 198（−5.4%）、BE 173（−17.7%）、CEG 264（−10.1%）、3037 638（−15.8%）價內**。

**合計 20 筆，13 筆價內。** 三個教訓：

1. **🅿 不是分散。** 11/15 把 AI 電力當作跟 AI 硬體不同的類別，BE、CEG 一週就證明它們是同一個賭注。**從本週起 🅿 併入 🅰。**
2. **真正不相關的只有 🅷。** 20 筆裡只有 ALKS 兩筆、NET（剛好有 10% 緩衝）安全。
3. **每週都新增 SP = 一直往同一個方向加碼。** 每週選 5–8 檔、30Δ，在單邊行情裡等於每週加一層同方向的部位。三週下來，同一個 AI 風險因子上堆了 13 筆價內部位。**這是流程問題，不是選股問題**——建議在 skill 裡加一條上限（見本節最後）。

### 修正：上週 ALKS 的 💰 是假訊號

上週報告寫「ALKS 是本週唯一不帶財報的 💰（IV/HV 1.69）」。本週檢查原始報價時發現，ALKS 12/18 到期 42 put 的報價是 **bid 0.60 / ask 4.70**，`vol_metrics.py` 拿這個寬價差的中間價（2.65）去反推 IV 和殖利率，得出 IV 50%、年化 85%。**週末或流動性差的履約價，價差寬到中間價根本不是一個能成交的價格。**

**修正（`scripts/vol_metrics.py`）：** `mid_price()` 拒絕 (ask − bid)/mid > 50% 的報價，退回最近 4 天內的 lastPrice 或 HV。修正後 ALKS 變成 `HV*` 30%、年化 put 殖利率 22%、**不再是 💰**。上週（11/15，週日跑的）的 💰 判斷大概率是同一個問題造成的。ALKS 的兩筆部位目前都價外，影響不大，但**上週推薦它的主要理由不成立**。

### 本週候選

**相關性標註：** 🅰 AI（硬體、半導體、AI 電力，本週起合併） ｜ 🆂 SaaS ｜ 🅷 醫療

| 代號 | 策略 | 量化分數 | IV | 30Δ 履約價 | 年化殖利率 | 相關 | 備註 |
|---|---|---:|---:|---:|---:|---|---|
| **PCTY** | Sell Put | 36% | 44% | 164.5 | 35% | 🆂 | 💰 IV/HV 1.49；財報 2/4，不在期間內。**利率上升的受益者**：客戶資金孳息約 $118M（$3.5B 平均餘額 × 3.4%），**FY27 指引假設不會再升息**，12 月升息是上檔。11 月上修 FY27 指引（營收 $1.910–1.925B）。本週 −2.7%，跟 AI 群組不同軸。⚠ 週六報價 3.0/6.4 太寬，**週一開盤確認價差再下單** |
| **LLY** | Sell Put | 33% | 39% | 1,290 | 34% | 🅷 | 上週剛跑完四道檢查加入覆蓋池；FY26 指引上修中值 $5.5B；無財報。INCOME 排名低（11.4），但**分散價值是本週最高的**。⚠ 一口 = $129K 現金擔保，名目金額很大；QM 本週破線（不影響基本面判斷） |

**刻意不列（INCOME 高）：**

- **AAOI**（INCOME 75.8，第 1）：毛利率 −6.8%、只有 5 位分析師，不符合「被指派也願意長抱」（跟上週同理由）。
- **DELL** ⚠ 11/24 財報 → 財報後再看。
- **LITE**：MRVL 全股票併購（1 LITE = 4.5 MRVL），賣的是 MRVL 的波動。
- **NVDA**（IV/HV 1.19，接近 💰）：**SEC 會計調查期間，四道檢查無法完成**，不符合規則 6。
- **SMCI**：同類理由——公司本身有會計爭議的歷史，在 NVDA 會計調查期間不碰同一類風險。
- **BE、CEG、DDOG、COHR**：11/15 的部位已經價內，再加就是同一個賭注加碼。
- **WDC、MU**：10/23 已被指派，手上已經有股票；MU 另有 ⚠E。
- **VRT、ANET、VST、FSLR、OKLO、PLTR**：🅰（或本週證明跟 🅰 同向）；目前已經有 13 筆價內的 🅰 部位，**不再增加 AI 曝險**。FSLR 另有指引下修。
- **SNOW、CRM、PL** ⚠E → 財報後再看。
- **OWL**（42%）：Blue Owl 是 AI 資料中心融資的主要資金來源之一，跟 CRWV CDS 同一條「客戶的錢從哪來」軸線。
- **台股（3037、3026、3711、3044、6173、2327、2408）**：全部是 HV 理論值，HV 被崩跌灌大；3037 已經有兩筆價內部位、3026 深度價內 53%。**台股收租繼續暫停。**
- **ALKS**：修正後年化 22%、HV*，已經有兩筆部位。

**被指派部位怎麼處理：** WDC（成本 320）、MU（820）、CRM（240）、SNOW（310）、PL（12）。這幾檔現在的 30Δ covered call 履約價都在成本以下——**在成本以下賣 CC 等於鎖定虧損**。建議：只在履約價 ≥ 成本時才賣 CC（目前權利金很少），否則先持有。四道檢查的結論沒有改變（選入時就是以「被指派也願意長抱」篩的），問題在部位集中度。CRM、SNOW 12/2 財報、MU 12 月中財報前不賣 CC。

**本週重點：** 本週最重要的不是選新候選，而是**不再往 🅰 加碼**。PCTY 是唯一「💰 + 無財報 + 跟 AI 不同軸 + 利率上升反而受益」的名字；LLY 權利金不算高，但是覆蓋池裡分散價值最高的。DELL、NVDA 的 INCOME 很高，但一個有財報、一個在會計調查中，刻意不列。

**本週不建議收租：** RTX（31% CC，HOLD）、LMT、NOC、GD——國防是本週最抗跌的群組，但量化分數 23–32%，權利金不夠，而且國防預算增量在民主黨國會下會變小。2317（39%，HV 理論值）台股暫停。它們被排除是因為權利金不夠或時機不對，不是不看好。

### 建議新增的流程規則（待使用者決定）

把「每週 5–8 檔」改成**「同一相關類別（🅰／🆂／🅷）同時未平倉的 SP 不超過 N 筆」**，例如 🅰 最多 3 筆。三週累積下來的 13 筆價內部位裡有 11 筆是 🅰——如果有這條上限，11/07 和 11/15 兩批的 🅰 候選大部分不會被加進去。

---

## 7. 工具修正

| 檔案 | 修改 | 理由 |
|---|---|---|
| `scripts/vol_metrics.py` | `mid_price()` 新增 `MAX_SPREAD = 0.5`：(ask − bid)/mid > 50% 視為沒有真實報價 | 週末或冷門履約價的寬價差讓 ATM IV 反推和市場殖利率都失真（ALKS：0.60/4.70 → IV 50%、年化 85%、假 💰）。這個函式同時用在 IV 反推和殖利率，**在函式本身修，兩個用途一次修好** |
| `scripts/test_vol_metrics.py` | 新增兩個測試：太寬的價差 → None；正常價差保留 | 全部測試通過 |

**另外：** QM Stage 3 第一次跑時 7 檔有 5 檔評分 `n/a`——原因是 Yahoo 在掃完 8.5k 檔之後短暫限流（重跑時每檔 5–9 秒就完成，`--from-stage 3` 重跑後全部有分數）。這是暫時性問題，不是程式錯誤，所以沒有改程式。

---

## 8. 覆蓋池調整

### ➕ 新增

無。觀察名單 21 檔，低於群聚門檻；MDT 照原計畫等 11/24 財報。

### ⏸ 待決

- **MDT**：11/24 財報後決定（有機成長指引 7.25–7.75%、EPS $5.94–6.00；MiniMed 分拆狀態待確認）。**本週的崩跌讓「非 AI」名字的分散價值更明確**，但仍要等財報完成「法說指引」這一道。
- **NVDA**：**不移除，但標註「四道檢查暫停」。** 賽道沒有變（需求、指引都在上修），但 SEC 會計調查讓「法說指引」和「管理層達標紀錄」兩道暫時無法評估。調查範圍公開後重新評估；如果調查跟營收認列有關，再考慮是否移出（理由會是公司治理，不是股價）。

### ✅ siwafer 基本面複查（上週承諾的）

上週寫「siwafer 量化連續墊底，下週若仍無基本面改善，會做一次基本面複查」。複查結果：

- **產業：** 環球晶 11/3 法說說 **2027 年供需比今年更緊**，12 吋產能滿載、8/6 吋接近滿載；Q4 需求超出原本預期，部分客戶**願意提前接受漲價**以爭取產能。合晶 6 吋年初已漲約 10%；台勝科 12 吋新廠滿載，漲價反應正面。
- **法人：** 預估 12 吋供需缺口 2026 年底 ~8% → 2027 年底 15% → 2028 年底 24%；需求年增 9–12%，供給年增 1–3%。
- **為什麼量化墊底：** 多數產品仍依長約或 2025 年議定的價格出貨，漲價要到 2027 Q1 才會反映在 ASP 上——**EPS 是落後指標**，量化分數抓的就是 EPS。
- **結論：保留。** 基本面在改善，量化低分是時間差，不是賽道問題。

### ➖ 移除

無。覆蓋池美股 AI 群組週跌 15–25%、台股 33 檔裡大部分跌超過 20%——**依規則，價格／QM 訊號不作為移除理由。**

---

## 9. 下週觀察清單

| 日期 | 事件 | 看什麼 |
|---|---|---|
| 11/23（一） | 台股禁平盤以下放空生效；國安基金是否持續 | 融資是否繼續減少、外資期貨淨空是否回落 |
| 11/24（一） | **DELL、MDT 財報** | DELL：AI server backlog、**取消單**、客戶融資狀況；MDT：決定是否加入覆蓋池 |
| 11/26–27 | 美國感恩節休市 / 半天 | 流動性薄，波動可能放大 |
| 持續 | NVDA SEC 調查範圍、CEO 人選 | 調查是否跟營收認列有關 |
| 持續 | CRWV CDS | 1,232bp 以上是否繼續擴大；CDS ETF 是否上市 |
| 12/2 | CRM、SNOW 財報 | 被指派部位；💰 名字財報後才能賣 |
| 12/4 | 11/07 收租部位到期 | MU 630、3037 666 價內 |
| 12/8–9 | **FOMC** | 25bp vs 50bp；跟 AI 信用壓力疊加的尾部風險 |
| 12/10 | ERCOT 提交資料中心審查報告 | Texas「蓋不蓋得出來」的第一份官方數字 |
| 12 月中 | MU 財報 | |
| 12/18 | 11/15 收租部位到期 | DDOG、COHR、BE、CEG、3037 價內 |
| 1/12、1/19 | Texas 議會開議、Hinojosa 就任 | |

---

## ⚠️ 限制

- 選擇權資料在週六抓取，週末報價普遍偏寬；本週修正了 `mid_price()`，但部分名字的 IV 改用週五的 lastPrice 反推，週一開盤後可能不同。
- NVDA SEC 調查的細節只來自 Reuters 引述的兩位知情人士（透過二手報導），具體科目未公開。
- NVDA Q4 指引的部分細節（例如年度成長率 70% vs 75%）各家報導不一致；本報告採用 8-K 摘要的 $130B ±3%、毛利率 71–72%。
- FSLR 下修後的 2026 年指引數字沒有找到原文。
- 台股融資 −637 億、主動式 ETF 贖回來自新聞標題，非交易所原始資料。
- 本報告由 Anthropic 的 Claude 協助撰寫，對 Anthropic IPO 只做事件描述。
- 量化分數看不到會計調查、治理、政策風險，也看不到本週的崩跌。

---

## 資料來源

- 美股盤勢：[CNBC：五大原因](https://www.cnbc.com/2026/11/20/sp-500-correction-market-sell-off.html)、[CNBC 11/19 盤勢](https://www.cnbc.com/2026/11/19/stock-market-today-live-updates.html)、[NBC News](https://www.nbcnews.com/business/markets/anthropic-shares-markets-selloff-nasdaq-rcna610394)、[247wallst：最大反轉](https://247wallst.com/investing/2026/11/20/the-sp-500-just-had-its-biggest-reversal-since-march-2020/)、[stockinvest.us](https://stockinvest.us/digest/digest-us-market-close-2026-11-20)、[The Glass Desk 週回顧](https://theglassdesk.substack.com/p/weekly-market-review-nov-20-2026)、[Schwab](https://www.schwab.com/learn/story/stock-market-update-open)
- NVDA 財報：[CNBC](https://www.cnbc.com/2026/11/17/nvidia-nvda-earnings-report-q3-2027.html)、[Yahoo Finance 即時](https://finance.yahoo.com/technology/live/nvidia-live-updates-interim-ceo-kress-prepares-for-q3-earnings-with-huang-reportedly-planning-comeback-153114076.html)、[Stocktitan 8-K 摘要](https://www.stocktitan.net/sec-filings/NVDA/8-k-nvidia-corp-reports-material-event-1b8846aa7232.html)、[BigGo：Q4 指引不含中國](https://finance.biggo.com/news/a35c2b80-8a21-463b-9e3e-1286e70905f8)、[Fortune](https://fortune.com/2026/11/17/nvidia-q3-earnings-colette-kress-madison-huang/)、[TipRanks：目標價下修](https://www.tipranks.com/news/nvidia-stock-price-forecast-analysts-cut-targets-despite-strong-q3)、[FX Leaders](https://fxleaders.com/news/2026/11/20/nvidia-nvda-stock-forecast-ceo-search-regulatory-probes)、[CNBC：董事會不考慮回任](https://www.cnbc.com/2026/11/16/nvidia-stock-price-jensen-huang.html)
- NVDA SEC 調查：[Euronext（Reuters）](https://live.euronext.com/en/financial-news/nvidias-accounting-focus-us-sec-investigation-sources-say)、[Finimize](https://finimize.com/content/sec-is-probing-nvidias-accounting-reuters-reports)、[Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/nvidia-stock-plunge-wipes-nearly-212722915.html)、[Motley Fool](https://www.fool.com/investing/2026/11/20/here-is-why-nvidia-stock-crashed-on-friday/)
- Anthropic IPO：[Constellation Research](https://www.constellationr.com/insights/news/anthropic-prices-shares-83-opens-11150-closes-8717)、[TechRepublic](https://www.techrepublic.com/article/news-anthropic-ipo-nasdaq-trading-debut/)、[Al Jazeera](https://www.aljazeera.com/economy/2026/11/19/anthropic-starts-trading-in-the-us-after-blockbuster-ipo)
- 政策：[CNBC：Trump 海外資料中心稅](https://www.cnbc.com/2026/11/20/trump-data-centers-ai-companies-tax.html)、[Axios](https://www.axios.com/2026/11/20/us-ai-trump-data-centers-overseas)、[Forbes：Commerce 許可證新規](https://www.forbes.com/sites/guneyyildiz/2026/11/21/trump-wants-ai-data-centers-in-west-virginia-the-gulf-wants-them-too-and-needs-his-permission/)、[247wallst](https://247wallst.com/investing/2026/11/21/trump-threatens-a-tremendous-tax-on-companies-that-build-data-centers-overseas/)
- Fed：[Seoul Economic Daily：Waller](https://en.sedaily.com/world/2026/11/19/feds-waller-again-floats-half-point-hike-says-shock-may-be)、[The Defiant：升息機率](https://thedefiant.io/news/markets/december-fed-hike-odds-ease-in-futures-based-monitor)、[COINOTAG](https://en.coinotag.com/fed-december-rate-hike-odds-90-fomc-decision)
- AI 信用：[CNBC：CDS ETF](https://www.cnbc.com/2026/11/18/ai-credit-default-swaps-coreweave-debt.html)、[The Private Banker：1,232bp](https://leprivatebanker.com/2026/11/20/ai-credit-gauges-worsen-as-coreweave-default-swaps-widen-toward-1233-basis-points-and-oracle-hits-a-one-month-high/)、[Coinpaper：CRWV −26%、MU −24%](https://coinpaper.com/39187/ai-stocks-crash-as-core-weave-loses-26-and-micron-plunges-24-in-one-week)
- 台股：[墨新聞：11/20 收盤](https://more-news.tw/774100/)、[風傳媒：三大法人](https://www.storm.mg/article/11183524)、[民視：證交所](https://finance.ftvnews.com.tw/news/detail/2026B21W0137)、[聯合報：11/19 −1,768](https://udn.com/news/story/12806/9889285)、[今周刊：四禍首](https://businesstoday.com.tw/article/category/183008/post/202611190008)、[Yahoo：限空令 2.0](https://tw.news.yahoo.com/%E5%8F%B0%E8%82%A1%E5%A4%B1%E9%80%9F3-%E5%8F%B0%E8%82%A1%E6%9A%B4%E8%B7%8C1768%E9%BB%9E-%E9%87%91%E7%AE%A1%E6%9C%83%E7%A5%AD%E9%99%90%E7%A9%BA%E4%BB%A42-0%E6%95%91%E5%B8%82-%E6%98%8E%E8%B5%B7%E8%B7%8C3-064900402.html)、[聯合報：國安基金進場](https://udn.com/news/story/7238/9893388)、[鉅亨：國安基金](https://news.cnyes.com/news/id/6669743)、[yam：外資買記憶體](https://n.yam.com/Article/20261121454613)、[台股廣度日報](https://breadthdaily.com/tw/)
- 產業：[TrendForce Q4 記憶體](https://www.trendforce.com/presscenter/news/20260930-13258.html)、[Yahoo：光通訊 11/5](https://finance.yahoo.com/markets/stocks/articles/applied-optoelectronics-plunges-15-coherent-165726137.html)、[Yahoo：Vistra Texas](https://finance.yahoo.com/markets/stocks/articles/vistra-plunges-13-5-texas-180149225.html)、[Benzinga：BE](https://benzinga.com/trading-ideas/movers/26/11/63504113/bloom-energy-stock-plummets-amid-ai-selloff-fears)、[DCD：Hinojosa](https://datacenterdynamics.com/en/news/texas-governor-elect-gina-hinojosa-promises-continued-data-center-moratorium-further-legislation)、[E&E News：Texas](https://www.eenews.net/articles/texas-data-center-approval-halt-scrambles-grid-plans/)、[rallies.ai：軟體股](https://rallies.ai/news/us-software-stocks-fall-in-broader-tech-selloff-after-anthropic-debut-e20e3b8f7e00f56c)、[Morningstar：國防](https://morningstar.com/news/dow-jones/202611043148/defense-stocks-slump-amid-fears-democrats-could-hold-back-military-spending)
- 個股：[富果：日月光法說 10/29](https://blog.fugle.tw/post/earnings-call-3711-2026-10-29)、[vocus：日月光法說 10 月](https://vocus.cc/article/6ae3bff9fd89780001458591)、[vocus：高盛看欣興 Q3](https://vocus.cc/article/6ae13b20fd89780001b3f36a)、[vocus：欣興 Q3 財報分析](https://vocus.cc/article/6ae2b2b0fd8978000150ef3d)、[Quiver：FSLR 下修](https://www.quiverquant.com/news/First+Solar+Falls+as+Investors+Continue+to+Digest+Lowered+2026+Outlook+and+Pressure+on+Rate-Sensitive+Solar+Shares)、[Trefis：FSLR](https://www.trefis.com/stock/fslr/articles/625585/6-red-days-in-a-row-first-solar-stock-is-down-19/2026-11-17)、[Stocktitan：PCTY Q1 FY27](https://www.stocktitan.net/news/PCTY/paylocity-announces-first-quarter-fiscal-2027-financial-r19m0s4gv8rp.html)、[Yahoo：PCTY 法說](https://finance.yahoo.com/markets/stocks/articles/paylocity-holding-corp-pcty-q1-052231506.html)、[247wallst：CRM](https://247wallst.com/investing/2026/11/09/is-salesforce-a-falling-knife-or-is-the-worst-over/)
- 矽晶圓：[壹蘋：環球晶法說](https://news.nextapple.com/finance/20261104/BF11CF411683F6BCBFDB8F178D8C1827)、[工商時報：漲價循環](https://www.ctee.com.tw/news/20261005700186-430501)、[旺得富：缺貨時間點](https://wantrich.chinatimes.com/news/20260824900326-420101)
- QM 掃描：[2026-11-21-qm-scan](2026-11-21-qm-scan.md)
