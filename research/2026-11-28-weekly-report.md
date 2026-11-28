# 週報 2026-11-28 — 人回來了，帳還在；AI 反彈救回一半收租部位，醫療群聚回到門檻以上、寬度創新高

> 資料截至：美股 **11/27（五）半天交易收盤**、台股 **11/27（五）收盤**。選擇權資料抓取於 11/28（六），週末報價價差偏寬（`mid_price()` 已拒用過寬價差，見上週第 7 節）。
> 非投資建議。
> **利益揭露：** 本報告由 Anthropic 的 Claude 協助撰寫。文中提到 Anthropic（ANT）只作為市場事件描述，不對 ANT 做任何投資判斷。
> 台灣九合一選舉＋核電公投今天（11/28）投票，**撰寫時尚無開票結果**，下週一開盤反應不在本報告範圍內。

---

## 0. 三個結論

1. **NVDA：「人」的問題解決了，「帳」的問題沒有。** 董事會 11/23 一致決議讓 Jensen Huang 復任 CEO，NVDA 單日 +31%（2003 年以來最大單日漲幅），但週二、週三連跌 −7%、−8.3%，回吐一半以上，週收 150.49（+19.9%）。S&P 把 NVDA 的 AA 評等列入負向觀察（key-man、中國曝險、**內部控制**），SEC 調查與董事會內部調查都還在進行，範圍仍未公開。**覆蓋池的「四道檢查暫停」標註維持不變**——上週說的是「盈餘數字本身可不可信」，這週沒有任何新資訊回答這個問題。
2. **反彈是 AI 全面回補，但信用市場沒有跟著回來。** S&P +5.6%（2025 年 4 月以來最好的一週）、Nasdaq +6.7%、SOX +9.3%、VIX 35.9 → 23.8；加權指數 +9.1%。但 **CRWV 5Y CDS 在 11/25 升到 1,314bp**（隱含違約機率約 68%），同一週 CRWV 股價 +11.7%——**股票在反彈，債權人在加價買保險**。股債分歧是本週最值得記住的訊號：反彈的是估值，不是「AI 資本支出的錢從哪來」這個問題。12/9 升息 25bp 已經定價約 99%。
3. **QM 觀察名單 36 檔（≥ 25 門檻），醫療 15 檔——寬度是這一輪最高的一次。** 醫療在 11/07（10／28 檔）、11/15（12／44 檔）都居首，上週名單縮到 21 檔、低於門檻不解讀，本週回到門檻以上。ABBV、LLY 就是前兩次群聚提名、跑完四道後加入的；兩檔上週被 QM 踢出，所以本週覆蓋池 health 群組沒有一檔在觀察名單上，新的 15 檔是**醫材／診斷／生技**，跟現有的製藥不同子產業。依 2026-09-24 的規則，QM 群聚只能提供候選名單：**本週新增 MDT**（不是因為 QM——MDT 不在觀察名單上——而是 11/24 財報完成了排定的四道檢查）；EW、REGN 列為下週跑四道的候選。

---

## 1. 宏觀

| 指標 | 11/27 收 | 週變化 | 解讀 |
|---|---:|---:|---|
| S&P 500 | 7,297.49 | **+5.6%** | 2025 年 4 月以來最好的一週；11 月仍可能是 2008 年以來最差的 11 月 |
| Nasdaq | 24,129.50 | **+6.7%** | |
| Dow | — | +5.5% | |
| SOX | 9,186.71 | **+9.3%** | 週三一度 −8%，週四休市後回補 |
| VIX | **23.81** | 35.89 → 23.81 | 離開恐慌區 |
| 10Y | 4.94% | +3bp | 跟股市脫鉤——**上週股跌債漲、這週股漲債平**，利率不是這兩週的驅動因子 |
| 12/9 FOMC | 升 25bp 機率 ~99% | — | 1 月前升息兩次的機率約 60% |
| CRWV 5Y CDS | **1,314bp**（11/25） | 1,232 → 1,314 | 另有報導 1,407bp、高點 1,534；債務 $47.5B，2027 年到期約 $11B，公司稱仍符合契約條款 |
| 加權指數 | **39,308** | **+9.09%**（+3,275 點） | 月線 −13.06%（11/30 月底結算）；仍卡在年線下 |

**一週時間線：**

| 日期 | 事件 |
|---|---|
| 11/22–23（日–一） | NVDA 董事會一致決議 Jensen Huang 復任 CEO（8-K，Trump 公開施壓）；NVDA **+31%** 至約 $165，市值單日增加近 $1T；CRWD 財報 beat-and-raise 同時宣布 **$43.9B 全股票併購 Zscaler** → CRWD −11% |
| 11/24（二） | 台股 **+8.99%**（收 40,122）；NVDA −7%；**DELL、MDT 財報**；ALKS 無消息 +7.9% |
| 11/25（三） | **USTR 公布 Section 301 調查結果**：台灣 15% 不疊加關稅、半導體列入擬議豁免清單、備案最高 25%、2027 年 1 月公聽會 → 台股 −1,927 點（盤中 −3,400）；NVDA −8.3%、SOX 一度 −8%；S&P 把 NVDA 列入負向觀察；CRWV CDS 1,314bp |
| 11/26（四） | 美股感恩節休市；台股 +956 點，記憶體（2344、2408、8299）、被動元件（2327 等）、ABF（3037）漲停 |
| 11/27（五） | 美股半天，S&P 週線 +5.6%；台股 +156 點收 39,308；外資連 10 賣（約 296 億，今年累計約 3.5 兆），投信承接 |

**台股細節：** 有評論認為 11/25 的大跌主因是全球晶片賣壓（SOX 同日 −8%），301 只是標題——301 的實際內容（半導體擬豁免、15% 不疊加）比市場擔心的溫和，11/26 開盤即「利空淡化」。外資連 10 賣、OTC 11/27 −1.4%，**反彈主力是內資**。今天的選舉與核電公投結果，是下週一開盤的第一個變數。

---

## 2. 本週主題

### 2.1 NVDA：人回來了，帳還在

| 項目 | 狀態 |
|---|---|
| CEO | Huang 復任（11/23 8-K）；向員工道歉「違反行為準則」，拒絕說明接班計畫 |
| 股價 | 11/20 125.53 → 11/23 ~165 → 11/25 149.30 → 11/27 **150.49**（週 +19.9%） |
| 信評 | S&P：AA 列入負向觀察，90 天內可能降一級；理由包括 key-man、中國曝險、**內部控制** |
| SEC 調查 | 進行中，範圍未公開 |
| 董事會內部調查 | 進行中 |

**判斷：** 市場在 11/23 把「人」的問題定價回去，接下來兩天的回吐是在重新定價「帳」的問題。S&P 的負向觀察理由裡明確寫了「內部控制」——**信評機構也還沒有答案**。量化表上 NVDA 41% BUY、Fwd P/E 9.1x，這個 9.1x 的分母（盈餘預估）正是被調查的對象，**依然不能當作資料點**。四道檢查維持暫停；觸發重新評估的條件不變：調查範圍公開。

### 2.2 反彈的品質：股票回來了，信用沒有

本週所有 AI 群組都在反彈（見第 4 節），但有三個訊號說明這不是「風險解除」：

1. **CRWV：股 +11.7%、CDS 1,232 → 1,314bp。** 股價跟債權人的看法方向相反。Oracle、Alphabet、SpaceX 的 CDS 也在歷史高點，SoftBank 有一天跌 14%。**「AI 資本支出靠舉債支撐」的問題，本週沒有任何新資訊讓它變好。**
2. **DELL 的 backlog 主要是「出不了貨」，而不是「新單加速」**（見 3.1）。
3. **外資連 10 賣，台股反彈主力是內資。**

上週說「驅動因子是 AI 專屬的」，這週的反彈也是 AI 專屬的——同一個因子往回走。**收租部位的風險結構沒有因為反彈而改變**（見 💵 節）。

### 2.3 醫療：第一個有寬度的 QM 群聚

觀察名單 36 檔，醫療 15 檔（42%）：REGN、IDXX、LIVN、TFX、ADMA、PRVA、KIDS、LH、RYTM、EW、AZTA、MEDS（EP），以及本週已突破的 SLN、CHE、XERS。

- **為什麼可以解讀：** 2026-09-24 設門檻的理由是「~1,000 檔過 RS、個位數有型態時，3 檔同產業是雜訊」。本週 36 檔觀察名單裡 15 檔同產業是 **42% 的集中度**；而且這是醫療第三次在門檻以上居首（11/07 10 檔 → 11/15 12 檔 → 本週 15 檔），不是單週現象。
- **基本面面向：** Raymond James 稱醫療為「反 AI 交易」；Goldman 認為醫療是明年少數盈餘加速的產業之一；Zacks 統計科技股跌 2% 以上的日子，醫療平均超額 2.6%。醫材端的共同驅動是**手術量成長**（心血管、結構性心臟、EP 特別強）。
- **但要注意：** 本週 AI 反彈時，覆蓋池 health 群組只漲 0–3.4%（ALKS 除外）——醫療是「AI 跌時的避風港」，AI 反彈時不會跟漲。**它的分散價值正是來自這個不同步。**
- **跟覆蓋池的交叉：** 覆蓋池 health 五檔（ALKS、PGNY、LNTH、ABBV、LLY）**沒有一檔在觀察名單上**（ABBV、LLY 上週被踢出，依規則不移除）。這一輪的群聚落在醫材與診斷，覆蓋池的 health 偏製藥——這是「health 要不要往醫材延伸」的問題，見第 8 節。

### 2.4 Anthropic（只描述事件）

ANT 週收 91.88（+3.3%，上週收 88.91）。可能在 12/11 納入 Russell 1000。本報告不對 ANT 做任何判斷。

---

## 3. 財報與事件

### 3.1 DELL（11/24，FQ3 FY27）— beat-and-raise，但 backlog 要拆開看

| 項目 | 數字 |
|---|---|
| 營收 | **$54.9B（+103%）** |
| AI server 營收 | $22B（+291%） |
| AI backlog | **$95B → $132.3B** |
| 本季 AI 新訂單 | $60.2B（**季增約持平**） |
| FY27 營收指引 | $192B → **$202B** |
| FY27 AI server 指引 | $74B → **$78B** |
| FY27 adj. EPS 指引 | $25.50 → **$29.68**（共識 $26.02） |
| 庫藏股 | $25B |

**法說語氣：** 自信、大幅上修。**但 backlog 增加主要是因為出貨受限**——新訂單季增持平，backlog 卻從 $95B 漲到 $132B，代表出不了貨的部分在堆積。backlog 是公司自己揭露的數字，未經審計。上週的問題是「取消單」與「客戶融資狀況」，法說沒有正面回答客戶融資問題（CRWV 類 neocloud 是 DELL 的重要客戶群）。

**管理層紀錄：** 連續上修全年指引，偏保守型（sandbag）。量化 51% BUY 為覆蓋池第一、Fwd P/E 9.2x。**結論：賽道與執行都過關，風險在客戶的資產負債表，不在 DELL 自己。**

### 3.2 MDT（11/24，FQ2 FY27）— 四道檢查的最後一道完成

| 項目 | 數字 |
|---|---|
| 營收 | $9.364B（報表 +4.5%、**有機 +6.5%**，高於指引中值約 50bp） |
| Non-GAAP EPS | $1.34（高於指引中值 1¢） |
| 心血管 | 有機 +10.4%；**心臟電燒 +58%（美國 +80%）** |
| 神經科學 | 有機 +3.2% |
| MiniMed 分拆 | 10/15 完成（醫材史上最大） |
| 併購 | 宣布收購 Contego Medical |
| FY27 指引 | **重申**：有機成長 7.25–7.75%、EPS $5.94–6.00 |

股價週跌 4.5%（99.94 → 95.41）——市場要的是上修，拿到的是重申；稅率 19.9% 是一次性項目。分析師：TD Cowen 目標價 $120（Buy）、Piper Sandler 升評 Overweight $120、Leerink $117、BTIG $109、UBS 下調至 $109（仍 Buy）、Barclays Equal Weight $100；MarketBeat 共識 Moderate Buy（19 Buy／8 Hold）、平均目標價 $104.62。**空方主要論點：** Hugo 手術機器人落後 Intuitive、長期利用率假設與成本通膨。

**四道檢查結論：** 產業（手術量成長、電燒是醫材最快的子市場之一）✅、分析師（多數看多，空方論點具體但不是賽道問題）✅、法說（指引重申、成長來源明確）✅、管理層（連續貼著或略高於指引中值，可信度高，不是大幅 beat 型）✅。→ **加入 health**（第 8 節）。量化 25% HOLD、Fwd P/E 15.1x。

### 3.3 CRWD（11/23，FQ3 FY27）— 最好的一季，被併購案蓋過

營收 $1.58B（+28%）、non-GAAP EPS $0.34；**淨新增 ARR $419M（+58%，史上最高），超過指引上緣 $70M 以上**。FY27 營收指引上修至 $6.078–6.084B、EPS $1.28。但 Q4 淨新增 ARR 成長指引 37–38%，從 58% 減速。同時宣布 **$43.9B 全股票併購 Zscaler**（每股 ZS 換 1.135 股 CRWD），當天 −11%，週跌 5.3%（SaaS 群組裡唯一下跌的）。**空方論點：** 稀釋、整合風險、併購套利者放空 CRWD 對沖。指引未含 ZS。

### 3.4 其他

- **WDC：** FQ1 營收 $4.38B（+55%）、毛利率 58.1%；FQ2 指引 $5.1B ±$0.1B（+69%）、毛利率 60–61%；管理層說需求能見度延伸到 2030–2031。下次財報 1/29。
- **ALKS：** 11/24 無公司消息 +7.9%，週 +13.5%；IV 跳到 61%（HV20 41%）。沒有找到原因，見 💵 節。
- **CRM、SNOW：** 12/2 盤後財報。CRM 共識 EPS $3.45、營收 $11.46B（公司指引 $11.42–11.50B）；BofA 看有機成長從 6.4% 加速到 7.4%、Agentforce 變現；年初至今 −25%。

---

## 4. 各產業簡評（週漲跌，11/20 → 11/27）

| 群組 | 週漲跌（由低到高） | 一句話 |
|---|---|---|
| bigtech | AMD 0.0%、MSFT +1.7%、GOOGL +3.6%、AAPL +4.7%、META +12.1%、**NVDA +19.9%** | NVDA 全是 CEO 復任的反彈；AMD 原地踏步 |
| ram | MU +8.8%、WDC +11.9%、2408 +16.4%、2344 +16.6%、3260 +17.0% | 台股記憶體 11/26 漲停；外資上週逆勢買的就是這一群 |
| tw | 2317 +4.3%、2330 +9.0%、2303 +9.0%、2382 +10.3%、3711 +12.5%、2308 +25.0%、**6669 +26.0%** | 伺服器與電源最強 |
| abf | SMCI +9.7%、8046 +13.4%、3044 +20.1%、3037 +20.3% | 3037 回到 646，三筆 SP 有兩筆回到價外附近 |
| aiinfra | ANET +4.2%、VRT +7.5%、DELL +14.0% | DELL 財報帶動 |
| saas | **CRWD −5.3%**、PAYC +1.6%、PCTY +4.4%、DDOG +5.3%、NOW +5.9%、PANW +6.8%、NET +7.9%、SNOW +8.4%、OKTA +8.4%、CRM +9.7%、PLTR +20.0% | CRWD 被 ZS 併購拖累；其他跟著大盤 |
| optics | FN +7.9%、LITE +11.7%、3008 +15.4%、COHR +19.5%、AAOI +24.2% | 高 beta 反彈 |
| power | CEG +0.3%、SMR +3.6%、OKLO +5.0%、VST +6.4%、FSLR +8.9%、BE +14.5% | CEG 落後，SP 264 仍深度價內 |
| leo | PL +6.4%、RKLB +12.0%、LUNR +14.0%、ASTS +15.4% | |
| defense | RTX +4.4%、NOC +5.1%、GD +6.4%、LMT +7.1% | 前向本益比 22–25x；民主黨國會下 $1.5T FY27 預算難過 |
| defsemi | MTSI +7.5%、MCHP +8.9% | |
| passives | 6173 +6.3%、3026 +9.0%、2492 +11.2%、2472 +15.3%、2327 +16.2% | 11/26 漲停 |
| siwafer | 3532 −2.1%、3016 +3.0%、6182 +11.4%、6488 +15.7%、5483 +20.9% | |
| health | LNTH +0.1%、PGNY +2.0%、ABBV +2.0%、LLY +3.4%、ALKS +13.5% | **AI 反彈週醫療不跟漲——這是分散價值的來源** |
| fins | MORN +1.0%、OWL +6.5%、HOOD +9.2% | |
| aiapps | UBER +5.0%、APP +14.6% | |

---

## 5. QM 掃描（`analyze.sh qm`，bigcap）

宇宙 8,587 → Stage 1 1,060 → Stage 2 **22 檔突破型態、0 檔 EP**。完整報告見同日的 QM Scan。

**🔴 本週觸發（9 檔）：** SLN、VLTO、EG、ADP、FSV、CHE、XERS、**TGLS（+23% 跳過 base high）**、KNSL。
**❌ 踢出：** COLM（held）、LFTO、STN、FCUV（EP held）、CAPR（EP filled）。

**觀察名單依產業（36 檔，≥ 25 門檻）：**

| 產業 | 檔數 | 名單 |
|---|---:|---|
| **Healthcare** | **15** | ADMA、AZTA、CHE、EW、IDXX、KIDS、LH、LIVN、MEDS、PRVA、REGN、RYTM、SLN、TFX、XERS |
| Consumer Cyclical | 7 | ASO、CRI、CROX、GAP、KTB、LTH、WWW |
| Financial Services | 4 | AXS、EG、HG、KNSL（全部是保險） |
| Industrials | 3 | GHC、SWIM、VLTO |
| Technology | 3 | ADP、GLOB、VIA |
| Real Estate | 2 | ESRT、FSV |
| Basic Materials | 1 | TGLS |
| Consumer Defensive | 1 | COTY |

**解讀：** 醫療第三次在門檻以上居首（11/07、11/15、本週）；**整份觀察名單裡沒有一檔 AI 硬體**——AI 群組本週是「反彈」，不是「整理後的型態」，QM 看不到它們。保險 4 檔（AXS、EG、HG、KNSL）也是典型的防禦／利率受益群。

**評分最高的突破型態：** LTH 46% BUY、LIVN 45%、RYTM 40%、ADMA 38%、KTB 36%；HG、TFX、EW 32% HOLD。

**跟覆蓋池的交叉：** 覆蓋池沒有任何一檔在觀察名單上。醫療群聚指向「health 群組該不該擴充」，見第 8 節。

---

## 6. 量化排序（`analyze.sh all`，0 錯誤）

| 代號 | 訊號 | 分數 | 備註 |
|---|---|---:|---|
| DELL | BUY | 51% | 營收 +103%、Fwd P/E 9.2x；財報剛過 |
| WDC | BUY | 50% | Fwd P/E 7.3x |
| 3037.TW | BUY | 50% | Fwd P/E 14.9x |
| CRM | BUY | 49% | Fwd P/E 12.4x；⚠ 12/2 財報 |
| 3711.TW | BUY | 48% | Fwd P/E 15.3x |
| FSLR | BUY | 48% | 營收 −22.8% |
| CEG | BUY | 47% | |
| LLY | BUY | 47% | Fwd P/E 27.3x |
| 6173 | BUY | 46% | |
| MU | BUY | 43% | Fwd P/E 3.2x；⚠ 12/18 財報 |
| DDOG、AAOI | BUY | 43% | |
| ALKS、ANET、VRT | BUY | 42% | |
| APP、NVDA、SNOW、LITE | BUY | 41% | NVDA 9.1x 不可用（會計調查） |
| 3260、6669、AMD、SMCI、3044 | — | 40% | |
| BE 38%、VST 37%、PL 36%、COHR 36%、2327 35%、2408 34%、CRWD 34%、MCHP 33% | | | |

**墊底：** 3008 0%、GOOGL 2%、HOOD 3%、2308 4%、6488 4%、2303 7%、NOW 8%、META 9%、2472 10%。（2308 週漲 25% 但量化 4%——量化看的是 EPS 與估值，不是價格。）

**補充（ad-hoc，醫療群聚）：** MDT 25% HOLD（Fwd P/E 15.1x）、EW 31% HOLD（31.1x）、REGN 25% HOLD（13.7x，營收 +36%）、IDXX 23% HOLD（42.6x）。全部 HOLD——分析師目標價空間 0–13%，股價已經走在前面。

---

## 💵 選擇權收租候選

> 篩選邏輯：量化分數 × 年化權利金殖利率（30Δ，約 30 天到期）。
> 只列「看好、且波動大到權利金值得收」的名字。非投資建議。
> 美股全部 `SRC = IV`（無 `HV*`）；台股是 HV20 理論值。

### 先檢討：部位現在在哪

**已被指派的股票（10/23 批，成本 = 履約價）：**

| 代號 | 成本 | 11/27 收 | 未實現 | 上週 |
|---|---:|---:|---:|---:|
| WDC | 320 | 292.11 | −8.7% | −18.4% |
| MU | 820 | 646.95 | −21.1% | −27.5% |
| CRM | 240 | 198.21 | −17.4% | −24.7% |
| SNOW | 310 | 276.29 | −10.9% | −17.8% |
| PL | 12 | 11.20 | −6.7% | −12.3% |
| 3026.TW | 690 | 353 | −48.8%（理論值） | −53.0% |

**11/07 批（12/4 到期，剩 4 個交易日）：**

| 代號 | 履約價 | 11/27 收 | 緩衝 | 狀態 |
|---|---:|---:|---:|---|
| ANET | 160 | 174.73 | +9.2% | ✅ |
| COHR | 175 | 223.79 | +27.9% | ✅ |
| WDC | 245 | 292.11 | +19.2% | ✅ |
| AMD | 415 | 424.54 | **+2.3%** | ⚠ 貼線 |
| NET | 250 | 296.79 | +18.7% | ✅ |
| ALKS | 42.8 | 50.99 | +19.1% | ✅ |
| MU | 630 | 646.95 | **+2.7%** | ⚠ 上週價內，本週回到價外 |
| 3037.TW | 666 | 646 | −3.0% | 🔴 價內（理論值） |

**11/15 批（12/18 到期）：**

| 代號 | 履約價 | 11/27 收 | 緩衝 | 狀態 |
|---|---:|---:|---:|---|
| ALKS | 44 | 50.99 | +15.9% | ✅ |
| DDOG | 170 | 165.75 | −2.5% | 🔴 |
| COHR | 198 | 223.79 | +13.0% | ✅（上週價內） |
| BE | 173 | 163.02 | −5.8% | 🔴 |
| CEG | 264 | 238.10 | −9.8% | 🔴 |
| 3037.TW | 638 | 646 | +1.3% | ⚠（上週價內） |

**11/21 批（12/18 到期）：** PCTY 164.5（181.03，+10.0%）✅、LLY 1,290（1,392.38，+7.9%）✅。

**合計 16 筆未到期，價內從 7 筆降到 4 筆**（3037 666、DDOG、BE、CEG）。AMD、MU 貼線，12/4 前任何一天 −3% 就會翻回價內。

**檢討：** 反彈救回的是 🅰 部位，但救回的原因是 AI 因子往回走，**不是分散奏效**。🅰 目前同時有 10 筆未到期 SP（ANET、COHR×2、WDC、AMD、MU、3037×2、BE、CEG），加上 WDC、MU、3026 的現股——上週提的「單一相關類別上限」仍待決定，**本週照上週的立場：不新增 🅰**。真正不相關的 🅷（ALKS×2、LLY）三筆全部價外、緩衝 8–19%。

### 本週候選

**相關性標註：** 🅰 AI（含 AI 電力） ｜ 🆂 SaaS ｜ 🅷 醫療

| 代號 | 策略 | 量化分數 | IV | 30Δ 履約價 | 年化殖利率 | 相關 | 備註 |
|---|---|---:|---:|---:|---:|---|---|
| **WDC** | **Covered Call**（被指派的現股） | 50% | 75% | **320**（= 成本） | ~4.3%／26 天（年化約 60%，以成本計） | 🅰 | 12/24 到期 320C 報價 11.90/15.55、mid ~13.7。**履約價 = 成本**：被叫走就是保本＋權利金，不被叫走就降成本到 ~306。財報 1/29 不在期間內。這是唯一不增加 🅰 曝險、反而降低它的交易 |
| **CRWD** | Sell Put | 34% | 60% | 200 | 50%（市場 mid 9.0） | 🆂 | 財報已過（11/23）。賽道：淨新增 ARR 史上最高、全年指引上修；**被指派也願意長抱**（覆蓋池名單，基本面本季最強）。股價跌是因為 ZS 全股票併購，不是業務。⚠ IV/HV 0.86 不是 💰；併購套利賣壓可能持續到交易完成；建議 12/31 到期。🆂 會變成 4 筆（NET 12/4 到期後回到 3 筆） |
| ALKS | Sell Put（**有條件**） | 42% | 61% | 47.9 | 57% | 🅷 | **本週唯一的 💰**（IV/HV 1.50）、不帶財報、報價價差正常（`SRC = IV`，不是上週的寬價差假訊號）。但：(1) 這會是**同一檔的第三筆** SP；(2) 無消息週漲 13.5%、IV 從 ~30% 跳到 61%——**市場在為某個未知事件定價**。規則 3 的精神是「IV 高是有原因的」，原因不明時不算白拿。**查到 IV 跳升原因前不做**；若是併購傳聞（對賣 put 有利），最多一口 |

**刻意不列（INCOME 高）：**

- **3037（INCOME 54.6，第 1）、3044、6173、3711、3026、2408、2327、6669、3260**：台股 HV 理論值，HV 被兩週的大跌＋漲停灌大；3037 已有兩筆部位（一筆價內）。**台股收租繼續暫停。**
- **AAOI**（50.1）：毛利率為負、分析師太少，不符合「被指派也願意長抱」。
- **DELL**（38.6，BUY 51%，財報已過）：**本週基本面最好的 🅰 名字**，但 🅰 已經 10 筆。12/4 到期後 🅰 會降到 4 筆（若 3037 666 被指派則是 4 筆 SP + 4 檔現股）——**如果 🅰 上限定為 3，DELL 是 slot 空出來後的第一順位**。
- **WDC SP、MU**：手上已有現股；MU 另有 ⚠E（12/18）。
- **LITE**（37.0）：MRVL 全股票併購，賣的是 MRVL 的波動。
- **BE、COHR、VRT、AMD、ANET、FSLR、VST、OKLO、SMR**：🅰，已有部位或同因子。
- **SNOW、CRM、PL** ⚠E（12/2–3、12/11）→ 財報後再看。CRM、SNOW 的現股在財報前也不賣 CC。
- **NVDA**：四道檢查暫停，不符合規則 6。**SMCI** 同理由。
- **LLY**（BUY 47%、25%）：已經有一筆 1,290 的 SP，同一檔不再加。

**被指派部位的處理（更新）：** 上週的原則是「只在履約價 ≥ 成本時才賣 CC」。WDC 因為 IV 75% 加上股價回到成本 −8.7%，**320 的 CC 第一次有像樣的權利金**（見上表）。MU（成本 820、現價 647，距離 27%）、CRM（240，⚠E）、SNOW（310，⚠E）、PL（12，⚠E 12/11）本週都還不賣。

**本週重點：** 最值得做的是 **WDC 320 Covered Call**——不新增任何風險，只把被指派的部位往保本推。CRWD 是唯一一檔「財報已過、基本面本季最強、股價因非業務原因下跌」的 Sell Put。ALKS 是唯一的 💰，但 IV 跳升原因不明，**刻意等**。DELL 分數第一但刻意不列，原因是 🅰 集中度，不是基本面。

**本週不建議收租：** MDT（17%）、EW（24%）、REGN（25%）、IDXX——醫療群聚的名字 IV 只有 26–35%，量化全部 HOLD（依規則 1，HOLD 只能做 CC，不做 SP），**權利金不夠**，不是不看好；國防 GD（14%）、MORN（💰 但 HOLD、CC 11.5）同理。

### 待決的流程規則（第二週提出）

**「同一相關類別（🅰／🆂／🅷）同時未平倉的 SP 不超過 N 筆」。** 本週的數字：🅰 10 筆、🆂 3 筆、🅷 3 筆。如果上限是 3，本週的決定不會改變（本週本來就不新增 🅰），但會讓 DELL 這類「基本面最好的 🅰」有明確的排隊規則，而不是每週重新判斷。**需要你決定 N 與是否寫進 `weekly-scan` skill。**

---

## 7. 工具修正

本週無程式修改。`analyze.sh all` 0 錯誤；美股選擇權全部 `SRC = IV`，上週的寬價差修正（`MAX_SPREAD = 0.5`）運作正常——ALKS 本週的 💰 是在正常價差下算出的，不是同一個問題。

---

## 8. 覆蓋池調整

### ➕ 新增

- **MDT → health。** 四道檢查完成（見 3.2）：手術量成長的產業、多數分析師看多、指引重申、管理層連續貼著指引中值交付。**不是 QM 訊號推動的**——MDT 不在觀察名單上，這是前兩週排定「等財報完成法說這一道」的結果。加入的理由之一是分散：health 是覆蓋池裡唯一在 AI 崩跌與反彈中都不同步的群組。

### 🔍 下週跑四道（QM 群聚提供的候選）

依 2026-09-24 規則，QM 群聚只能提供「值得去跑那四道」的候選，不能自己構成理由：

- **EW：** 產業（TAVR 手術量，管理層說成長來自手術量而非市佔）✅、法說（全年銷售成長上修至 ~11.5%、TAVR 9–9.5%）✅、管理層（上修）初步✅；**待查：分析師正反論點**，以及 Q4 指引隱含的季減。量化 31% HOLD、Fwd P/E 31.1x。
- **REGN：** Dupixent +35%（現在獨享利潤分成）、Eylea HD +62%；目標價 Guggenheim $1,100、Jefferies $1,065；**待查：Eylea HD '036 專利 PTAB、生物相似藥、法說指引原文**。量化 25% HOLD、Fwd P/E 13.7x。

### ⏸ 維持

- **NVDA：四道檢查暫停**，理由與觸發條件見 2.1。CEO 復任不影響這個判斷。
- **siwafer：** 保留（上週複查結論不變）。

### ➖ 移除

無。

---

## 9. 下週觀察清單

| 日期 | 事件 | 看什麼 |
|---|---|---|
| 11/28（六）晚 | **九合一選舉＋核電公投開票** | 下週一台股開盤；核電公投結果對 power 群組的台灣電力供給敘事 |
| 11/30（一） | 台股月底結算 | 月線 −13%；外資是否結束連 10 賣 |
| 12/2（三）盤後 | **CRM、SNOW 財報** | 被指派部位；CRM 看 cRPO、有機成長加速、Agentforce 變現 |
| 12/4（五） | **11/07 收租部位到期** | AMD 415、MU 630 貼線；3037 666 價內 |
| 12/4（五） | 11 月非農 | 對 12/9 升息幅度的最後一筆數據 |
| 12 月初 | MSCI 季度調整生效 | 台股權重 |
| 12/8–9 | **FOMC** | 25bp 已定價；看 1 月是否再升 |
| 12/10 | ERCOT 資料中心審查報告 | |
| 12/11 | ANT 可能納入 Russell 1000；PL 財報 | |
| 12/18 | **MU 財報**；11/15、11/21 批到期 | DDOG、BE、CEG 價內 |
| 持續 | NVDA SEC 調查範圍、S&P 評等決定（90 天內） | |
| 持續 | CRWV CDS | 股債分歧是否收斂 |
| 持續 | ALKS IV 跳升原因 | 決定是否開第三筆 |
| 2027/1 | Section 301 公聽會 | 半導體豁免是否確定 |

---

## ⚠️ 限制

- **選舉結果未知**：本報告撰寫時九合一與核電公投尚未開票。
- 選擇權資料在週六抓取；WDC 12/24 320C 的 mid 來自週五報價，價差 11.90/15.55 偏寬，**週一開盤確認再下單**。
- CRWV CDS 各家報導數字不一（1,314／1,407bp），本報告採用 1,314bp。
- CRWD 併購消息當天跌 11% 只有單一來源，週跌 5.3% 是 Yahoo 收盤資料。
- ALKS 11/24 的上漲沒有找到任何原因。
- 台股 11/23 單日漲幅是用 11/24 收盤與漲幅反推的，非原始資料。
- DELL backlog 為公司揭露數字，未經審計。
- 3026、3037 的部位與殖利率都是台股 HV 理論值。
- 本報告由 Anthropic 的 Claude 協助撰寫，對 ANT 只做事件描述。
- 量化分數看不到會計調查、治理、政策風險。

---

## 資料來源

**宏觀與市場**
- [At the close: S&P 500 records best week since April 2025](https://investinglive.com/stocks/at-the-close-s-p-500-records-best-week-since-april-2025)
- [S&P 500, Nasdaq End Best Week In Over A Year As AI Optimism Makes Comeback](https://finance.yahoo.com/markets/stocks/articles/p-500-nasdaq-end-best-212946185.html)
- [Stock market today, Nov 27: Dow, S&P 500, Nasdaq end holiday week with gains](https://finance.yahoo.com/markets/live/stock-market-today-firday-november-27-dow-sp-500-nasdaq-black-friday-holiday-091152065.html)
- [Markets Price a 99.4 Percent Chance of a December Fed Rate Hike](https://dailyletter.us/story/markets-price-99-4-percent-chance-of-december-fed-rate-hike-to-4-25-percent)
- [Fed's December Rate Hike Is Priced In, but January Remains Uncertain](https://www.investing.com/analysis/feds-december-rate-hike-is-priced-in-but-january-remains-uncertain-200692473)
- [CoreWeave Credit-Default Swap Spread Hits 1,314 Basis Points](https://www.tokenpost.com/news/investing/63230)
- [CoreWeave Bonds Plunge as AI Financing Fears Mount](https://www.roic.ai/news/coreweave-bonds-plunge-as-ai-financing-fears-mount-11-25-2026)
- [Credit Market Concerns Push CoreWeave CDS to Record Highs](https://www.gurufocus.com/news/9219743/credit-market-concerns-push-coreweave-crwv-cds-to-record-highs-amid-ai-infrastructure-debt-boom)

**NVDA**
- [NVIDIA 8-K 11/23 press release](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000090/nov23pressrelease.htm)
- [Nvidia stock has best day since May 2003 after Jensen Huang is reinstated](https://finance.yahoo.com/technology/article/nvidia-reinstates-jensen-huang-as-ceo-stock-rockets-141145439.html)
- [Nvidia brought Jensen Huang back. But the investigations aren't over (CNBC)](https://www.cnbc.com/2026/11/24/nvidia-jensen-huang-ceo-return.html)
- [Nvidia falls 8.3% as the chip selloff spreads](https://stockanalysis.com/news/nvidia-gives-back-half-huang-rally/)
- [S&P Weighs Nvidia Downgrade Despite Huang's Return](https://finance.yahoo.com/markets/stocks/articles/p-weighs-nvidia-downgrade-despite-080000741.html)
- [Nvidia's Huang apologizes for violating code of conduct](https://manilatimes.net/2026/11/26/business/foreign-business/nvidias-huang-apologizes-for-violating-code-of-conduct/2478045)

**台股**
- [台股一周反彈3,274點仍卡年線 外資連10賣（工商）](https://www.chinatimes.com/realtimenews/20261127003433-260410)
- [美國301關稅利空淡化 台股盤中勁揚逾1200點](https://tw.stock.yahoo.com/news/%E5%8F%B0%E8%82%A1%E7%9B%A4%E4%B8%AD-%E7%BE%8E%E5%9C%8B301%E9%97%9C%E7%A8%85%E5%88%A9%E7%A9%BA%E6%B7%A1%E5%8C%96-%E5%8F%B0%E8%82%A1%E7%9B%A4%E4%B8%AD%E5%8B%81%E6%8F%9A%E9%80%BE1200%E9%BB%9E-031720637.html)
- [美國301調查結果出爐 學者：履約、晶片關稅考驗待解](https://tw.news.yahoo.com/%E8%A9%B1%E9%A1%8C%E9%96%8B%E7%AE%B1-%E7%BE%8E%E5%9C%8B301%E8%AA%BF%E6%9F%A5%E7%B5%90%E6%9E%9C%E5%87%BA%E7%88%90-%E5%AD%B8%E8%80%85-%E5%B1%A5%E7%B4%84-%E6%99%B6%E7%89%87%E9%97%9C%E7%A8%85%E8%80%83%E9%A9%97%E5%BE%85%E8%A7%A3-051552274.html)
- [台股收漲956點 被動元件、PCB大噴漲（東森）](https://news.ebc.net.tw/news/business/582575)
- [台股收漲156點，站回10日線（CMoney）](https://www.cmoney.tw/forum/article/190176416)
- [2026九合一選舉 11/28 投票（商周）](https://www.businessweekly.com.tw/focus/blog/3023436)

**財報**
- [Dell earnings beat on AI strength, $25B buyback (CNBC)](https://www.cnbc.com/2026/11/24/dell-earnings-report-q3-2027.html)
- [Dell Doubled Revenue and Still Had to Explain a $132 Billion AI Backlog](https://moneymorning.com/2026/11/27/dell-ai-server-backlog-132-billion-earnings-november-2026)
- [Dell's $132.3B AI order wall, triple-filtered](https://dev.to/dicaria_data/dells-1323b-ai-order-wall-triple-filtered-17if)
- [Medtronic reports second quarter fiscal 2027 results](https://news.medtronic.com/2026-11-24-Medtronic-reports-second-quarter-fiscal-2027-results-performance-reflects-consistent-execution-across-the-portfolio)
- [Medtronic Q2 Cardiovascular Revenue Jumps 10%, Cardiac Ablation Surges 58%](https://finance.biggo.com/news/1c45a828-203f-48e4-8400-1c835bd2044b)
- [TD Cowen raises Medtronic stock price target](https://www.investing.com/news/analyst-ratings/td-cowen-raises-medtronic-stock-price-target-on-device-growth-outlook-93CH-5045377)
- [CRWD Q3 Earnings Beat Estimates on Strong ARR](https://finance.yahoo.com/markets/stocks/articles/crwd-q3-earnings-beat-estimates-120100191.html)
- [CrowdStrike Beats, Raises Guidance — Yet Stock Plunges After Zscaler Deal](https://longbridge.com/en/news/306526325)
- [CrowdStrike Q3 2027 earnings call (BigGo)](https://finance.biggo.com/news/US_CRWD_2026-11-23)
- [What to Expect When Salesforce Reports Q3 FY27 Earnings](https://news.alphastreet.com/what-to-expect-when-salesforce-reports-q3-fy27-earnings/)
- [Salesforce Q3 Outlook Puts Bank of America's Bullish Forecast to the Test](https://api.finexus.net/api/news/earnings/129741/html)
- [WDC Q1 earnings call highlights pricing strength and storage demand](https://www.zacks.com/stock/news/3017463/wdc-q1-earnings-call-highlights-pricing-strength-and-storage-demand)
- [Alkermes (ALKS) Stock Is Up 7.9% Today Without Company News](https://www.gurufocus.com/news/9218376/alkermes-alks-stock-is-up-79-today-without-company-news)

**醫療群聚**
- [Healthcare Stocks Become Anti-AI Bet as Investors Turn Defensive](https://www.advisorperspectives.com/articles/2026/10/27/healthcare-stocks-anti-ai-bet-investors-defensive)
- [Healthcare Rotation Underway: 3 Stocks Leading the Charge](https://www.investing.com/analysis/healthcare-rotation-underway-3-stocks-leading-the-charge-200670453)
- [Edwards Lifesciences Q3 2026 Earnings Call Highlights](https://www.gurufocus.com/news/9175543/edwards-lifesciences-corp-ew-q3-2026-earnings-call-highlights-broadbased-tavr-and-tmtt-strength-drives-raised-guidance)
- [Regeneron Soars 12% on Dupixent-Fueled Q3 Beat](https://www.tikr.com/blog/regeneron-soars-12-on-dupixent-fueled-q3-beat-one-of-our-strongest-years-ever)
- [Regeneron stock hits 52-week high at $991.85](https://ca.investing.com/news/stock-market-news/regeneron-pharmaceuticals-stock-hits-52week-high-at-99185-93CH-4983590)
- [What Q2 Medtech Earnings Reveal About the Rest of 2026](https://www.mddionline.com/business/what-q2-medtech-earnings-reveal-about-the-rest-of-2026)

**其他**
- [Defense Stocks Slump Amid Fears Democrats Could Hold Back Military Spending](https://morningstar.com/news/dow-jones/202611043148/defense-stocks-slump-amid-fears-democrats-could-hold-back-military-spending)
- [Anthropic, PBC (ANT)](https://stockanalysis.com/stocks/ant/)
