# 週報 2026-12-13 — 從營收到融資：Nscale 停工、NVDA 揭露 $118B 擔保；AVGO 證明大型雲端需求還在。台股週跌 10%，醫療群聚瓦解

> 資料截至：美股 **12/11（五）收盤**、台股 **12/11（五）收盤**（掃描執行時台股 12/14 盤中，見限制）。選擇權資料為美股週五收盤報價。
> 非投資建議。
> **利益揭露：** 本報告由 Anthropic 的 Claude 協助撰寫。本週 Nscale 暫停的 West Virginia 資料中心是**為 Anthropic 興建**的；文中提到 Anthropic 只作為市場事件描述，不對 Anthropic 或任何相關標的做投資判斷。

---

## 0. 三個結論

1. **AI 鏈的裂縫往下游走了一格：上週是 OpenAI 的「營收」，這週是 neocloud 的「融資」。** NVDA 12/9 交出延遲的 10-Q，揭露**最高 $118B 的擔保曝險**（其中 $105B 擔保 OpenAI 關係企業在 Ohio 的資料中心租約），並承認多家 neocloud 夥伴「募資、取得土地電力、或按時完工有困難」。隔天 **Nscale 因融資未到位暫停 West Virginia 園區**（$45B 的 Anthropic 算力合約），CAT −7.8%、VRT、BE 跟跌；週五 **DELL −8.9%**（Dell Financial Services 對 Nscale 有約 $2.54B 租約）、CRWV 盤中 −12%（Blue Owl 安排不到債務融資）。**同一週 AVGO 把 FY27 AI 營收指引從 $115B 上修到 $125B，週五 +8.7%**——大型雲端自己出錢的需求還在，靠借錢蓋的 neocloud 在斷鏈。
2. **台股承受雙重壓力：週跌 10.13%，外資五天賣超 1,299 億。** 12/11 單日 −2,066 點（−5.31%，史上第 6 大跌點），138 檔跌停；台積電失守 2,100。除了 AI 融資，還有 Reuters 報導 **NVDA 將對海外區域型雲端「只租不賣」**（Vera Rubin 世代起、防轉運中國）。**基本面和股價背離到極端**：欣興 11 月營收連 9 個月新高、把 2027 資本支出加五成到 891 億，股價週跌 23%；日月光 11 月營收年增六成，週跌 15%。美國這邊 FOMC 升息 1 碼到 4.00–4.25%、11 月核心 CPI 2.9%，12/10 S&P −2.9%、94% 成分股下跌，**「防禦股也沒地方躲」**。
3. **收租：12/18 到期批要處理三筆價內／貼線——CEG 264（−14%，幾乎確定被指派）、DDOG 170（−2.7%）、BE 173（+1.7%）**；上週開的 MSFT 430（+2.3%）與 MDT 90（+1.4%）都貼線。本週**不新增 🅰**，候選只有 12/18 到期後的 **PCTY、LLY 續做（都是 💰）**與條件式的 ANET。QM 觀察名單 31 檔，**醫療從 17 檔掉到 7 檔**——6 檔 held 畢業、5 檔破線——連續四週的群聚在大盤殺盤週解散。依規則，這對 health 覆蓋池沒有發言權。

---

## 1. 宏觀

| 指標 | 12/11 收 | 週變化 | 解讀 |
|---|---:|---:|---|
| S&P 500 | 7,066.17 | **−3.2%** | 12/10 −2.91%，2025 年 4 月以來最廣的殺盤；距 10/6 高點 −9.6% |
| Nasdaq | 23,587.96 | −2.5% | |
| SOX | 9,167.84 | −2.1% | 12/10 近 −5%，12/11 **+4.2%**（AVGO、MU） |
| VIX | 23.25 | 21.67 → 23.25 | 12/10 高到 26.23 |
| 10Y | 4.88% | **−14bp** | 升息後殖利率反而回到 5% 以下 |
| FOMC（12/9） | **+25bp → 4.00–4.25%** | 12-0 | Warsh：「沒有特別關注股市」 |
| 11 月 CPI（12/10） | 年增 3.7%；核心 **2.9%** | 符合預期 | 核心從 9 月 2.6% 一路往上 |
| Brent | 跌至 8 月以來低點 | 單日 −6% | 伊朗戰爭可能結束；航空股大漲（見 QM） |
| 加權指數 | **36,814.39** | **−10.13%** | 12/11 −2,066 點；外資週賣超 1,298.69 億；12/14 盤中反彈至 ~37,500 |

**一週時間線：**

| 日期 | 事件 |
|---|---|
| 12/7（一） | 台股 −4.0%；CRWV 宣布增資，neocloud 走弱 |
| 12/8（二） | 欣興董事會：2027 資本支出 891 億（+50%）、455 億長交期設備預購、第九次庫藏股 |
| 12/9（三） | **FOMC 升息 1 碼**；**NVDA 提交 10-Q**（$118B 擔保、重大內控缺失、neocloud 夥伴募資困難）；Nscale 開始「有序降載」；**AVGO 財報**（盤後） |
| 12/10（四） | CPI 符合預期、核心 2.9%；**Nscale 暫停 Monarch 園區**報導；CAT −7.8%、VRT −8%；S&P −2.9%、11 個類股全跌；**PL 財報**（Q4 指引低於預期） |
| 12/11（五） | AVGO +8.7%、MU +6.6%、SOX +4.2%；**DELL −8.9%**、CRWV 盤中 −12%；台股 −5.31%；Reuters：**NVDA 海外區域雲「只租不賣」**；盤後 WSJ：GitHub、Jane Street、OpenRouter 在 GPT-6.2 Astra 上的支出比前代同期少 95% |
| 12/14（一） | **ORCL 財報**（盤後，已由公司確認）；選擇權隱含 ±17% |

---

## 2. 本週主題

### 2.1 融資鏈：從「誰賺錢」到「誰借得到錢」

把過去四週串起來，AI 賣壓每週往鏈條的不同位置移動：

| 週 | 位置 | 事件 |
|---|---|---|
| 11/21 | 花錢的人 | NVDA 會計／治理調查 |
| 11/28 | 借錢的人 | CRWV 信用 |
| 12/7 | 賺錢的人 | OpenAI 營收卡在 ~$50B |
| **12/13** | **蓋房子的錢** | **Nscale 停工、NVDA $118B 擔保、Blue Owl 安排不到 CRWV 相關債務** |

**這週的新資訊在於「連接點」被量化了：**

- **NVDA 10-Q：** 擔保最高 $118B（7 月底 $108.5B，新增 $9.5B 給兩家設備出租商）；夥伴只放了 $712M 在 escrow。分析師估 neocloud 貢獻 NVDA 最近一季年增的約 60%。**這代表 NVDA 不只是賣 GPU 給 neocloud，還替它們的土地、電力、廠房融資背書**——如果 neocloud 斷鏈，NVDA 同時失去營收和承擔擔保。
- **Nscale：** 暫停 Monarch 園區，預計 2027 Q1 完成融資後復工；同日放棄 $1.65B 收購 Anyscale；FT 報導董事會考慮出售該園區。Anthropic 的 $45B 合約以 Nscale 取得融資為條件。**這不是需求取消，是供給端借不到錢**——但對下游供應商（CAT 的 2GW 發電機組、DELL 的租約、VRT 的散熱）效果一樣：出貨延後、驗收延後、租金起算延後。
- **DELL：** 量化 53% BUY（覆蓋池第三），但 Dell Financial Services 對 Nscale 的 $2.54B 租約是**量化分數看不到的客戶信用風險**。上週的結論「風險在客戶的資產負債表」這週具體到一個名字和一個金額。

**反方證據：AVGO。** FQ4 AI 營收 $22.3B（+245%）、FQ1 指引 $26B、FY27 AI 指引上修到 $125B。AVGO 的客戶是 Google、Meta、OpenAI 等**自己設計晶片、自己付錢**的大型雲端與模型公司。**AVGO 與 DELL 同一天一漲一跌，就是這週的主題：分化不在「AI 需求」，而在「誰付錢」。** META 週漲 9.9%（覆蓋池 bigtech 唯一上漲）也站在「花自己的錢」這一邊。

### 2.2 NVDA：重啟條件達成一半

| 條件（上週設定） | 狀態 |
|---|---|
| 10-Q 實際提交 | ✅ 12/9 提交；稱重大缺失未造成歷史或本季財報錯誤 |
| 內控缺失補救計畫 | ❌ 未見具體時程；分析指缺失也涵蓋未上報的吹哨者檢舉 |

**判斷：維持四道檢查暫停，而且理由變多了。** 除了管理層可信度（第四道），10-Q 揭露的 $118B 擔保把 NVDA 綁在 neocloud 的融資命運上——這是**產業位置（第一道）**的新風險：NVDA 不再只是賣鏟子的人，它也替挖礦的人擔保貸款。股價 127.53（距 10/6 高點約 −49%），量化 47% BUY、Fwd P/E 7.7x，**分母仍然不能用**。

### 2.3 台股：基本面與股價的極端背離

| 公司 | 11 月營收 | 週漲跌 |
|---|---|---:|
| 欣興 3037 | 197.5 億，年增 71%，連 9 月新高；2027 capex +50% | **−23.4%** |
| 日月光 3711 | ~950 億，年增 60%，連 5 月新高；LEAP 2027 可望再翻倍 | −15.4% |
| 台達電 2308 | — | **−20.4%** |
| 南電 8046 | 創高 | **−26.3%** |
| 台積電 2330 | — | −11.1% |

**兩個賣壓來源：** (1) 外資一週賣 1,299 億，是跟著美股 AI 融資疑慮的系統性撤出；(2) NVDA「只租不賣」（Reuters 引述 Huang，Vera Rubin 起、針對海外區域型雲端、不含美國雲端）。ODM 的生產本身不會停（緯創林憲銘：「再觀察」），但**客戶從「海外雲端業者」變成「NVDA 自己」**，對伺服器代工的議價與帳期的影響目前不明。載板與封測的需求面（2027 ABF 供需缺口 ~15%）本週沒有任何下修證據。

**判斷：** 這是本益比壓縮，不是盈餘下修。對 abf 群組（3037、3044 量化 52%、45%）而言，論點沒有變；但 HV%ile 93–96 代表**波動正處於一年最高**，不是收租的時機（見下）。

---

## 3. 財報與事件

### 3.1 AVGO（12/9，FQ4 FY26）— 不在覆蓋池，但是本週最重要的反證

| 項目 | 數字 |
|---|---|
| 營收 | $35.44B（+97%） |
| AI 半導體營收 | **$22.3B（+245%）**，共識 $21.3B |
| FQ1 指引 | 營收 $38.7B、AI $26B（+209%） |
| **FY27 AI 營收指引** | **$125B（原 $115B）** |
| Non-GAAP 毛利率 | 72.6%（−530bp，AI 晶片佔比上升） |

**法說語氣：** 自信、上修。**對覆蓋池的意義：** 支持 ANET（同一批大型雲端客戶的網通需求）與台灣封測／載板（ASIC 的 CoWoS 與 ABF 需求）。

### 3.2 PL（12/10，FQ3 FY27）— 被指派部位

營收 $107.1M（+32%，共識 $104.3M）、adj. EBITDA $9.3M、淨損收窄到 $16.8M；季後簽下 €450.8M 歐洲國防情報客戶擴約。**但 Q4 指引 $113–118M、EBITDA $1–6M 低於預期**，盤前 −13%。週收 11.85（週 +4.8%，12/11 單日 −4%）。量化升到 45% BUY（EPS surprise +150% 是虧損收窄的分母效應）。**成本 12、現價 11.85**——等於回到成本附近，不動。

### 3.3 其他

- **ORCL：** 12/14 盤後財報。RPO $664B、S&P 估約一半來自 OpenAI；上季自由現金流 −$5B。**這是 OpenAI 營收問題與融資問題第一次在一份財報上交會**——看 RPO 轉營收的速度、capex 與融資計畫。
- **MU：** 12/17 盤後；本週 +4.1%（覆蓋池 ram 唯一上漲）。TrendForce Q1 一般型 DRAM 合約價再 +3–8%，但 2028 年下跌機率升高。
- **CRWD、NET：** 上週 NSA 抗量子加密行情全數回吐（NET −19.4%、CRWD −13.4%）——**印證上週「是預期不是訂單」的判斷**。
- **航空：** Brent 單日 −6%（伊朗戰爭可能結束），UAL +10%、LTM +10%；QM 本週新增 3 檔航空 EP。

---

## 4. 各產業簡評（週漲跌，12/4 → 12/11）

| 群組 | 週漲跌（由低到高） | 一句話 |
|---|---|---|
| bigtech | NVDA −8.1%、AMD −6.8%、GOOGL −5.8%、MSFT −2.2%、AAPL −2.1%、**META +9.9%** | MSFT 止跌（上週 −8.7%）；AMD 的 OpenAI 合約讓它跟融資鏈綁在一起 |
| ram | 2408 −15.5%、2344 −14.4%、3260 −7.2%、WDC −3.7%、**MU +4.1%** | 台灣記憶體跟著外資賣，MU 跟著 AVGO 漲 |
| tw | **2308 −20.4%**、3711 −15.4%、2330 −11.1%、6669 −9.7%、2303 −8.9%、2317 −7.6%、2382 −3.1% | 2382 最抗跌（廣達正現金流） |
| abf | **8046 −26.3%**、3037 −23.4%、SMCI −12.0%、3044 −6.4% | 營收創高、股價跌最多（見 2.3） |
| aiinfra | **DELL −15.3%**、VRT −10.1%、ANET −3.3% | DELL、VRT 都是 Nscale 直接受害者；ANET 靠大型雲端撐住 |
| saas | NET −19.4%、OKTA −14.4%、CRWD −13.4%、DDOG −11.4%、NOW −10.5%、SNOW −9.6%、CRM −8.7%、PANW −5.7%、PAYC −4.9%、PCTY −3.5%、PLTR +1.1% | 資安回吐；人資軟體（PCTY、PAYC）最穩 |
| optics | 3008 −12.0%、AAOI −10.9%、LITE −0.5%、FN +3.0%、COHR +4.7% | |
| power | **SMR −23.0%**、BE −18.4%、CEG −8.9%、OKLO −8.2%、FSLR −3.4%、VST −2.8% | 資料中心電力敘事直接被 Nscale 打到 |
| leo | ASTS −14.4%、LUNR −10.1%、RKLB −0.2%、PL +4.8% | |
| defense | NOC −3.1%、LMT −2.7%、GD −1.3%、RTX −0.1% | |
| defsemi | MCHP −4.8%、MTSI +0.9% | |
| passives | 3026 −24.2%、6173 −20.7%、2492 −18.4%、2472 −16.0%、2327 −13.8% | 上週的漲幅全數回吐 |
| siwafer | 3016 −18.4%、3532 −16.6%、6182 −15.3%、6488 −12.6%、5483 −7.7% | |
| health | PGNY −4.0%、LLY −3.5%、MDT −2.9%、EW −1.7%、LNTH −0.2%、ABBV +0.4%、ALKS +0.6% | 跌得少，但也跌了——「沒地方躲」 |
| fins | OWL −7.9%、MORN −3.0%、HOOD −2.8% | OWL 是私募信貸——Blue Owl 正是 CRWV 融資失敗的那家 |
| aiapps | UBER −6.5%、**APP +15.8%** | APP 的上漲本週找不到明確催化劑 |

---

## 5. QM 掃描（`analyze.sh qm`，bigcap）

宇宙 8,587 → Stage 1 1,025 → Stage 2 **14 檔突破型態、5 檔 EP**。完整報告見同日的 QM Scan。

**🔴 本週觸發（4 檔）：** RYTM、PEPG、PUBM、HTHT。
**❌ 踢出（21 檔）：** held 6 檔（LH、IDXX、**REGN**、PRVA、SWIM、LIVN）；broken／faded／filled 15 檔（CROX、COTY、KIDS、AZTA、WWW、LTH、GHC、KTB、SWBI、TGTX、MAS、SUPN、TMDX、CHPT、ALVO）。**EP 上週 7 檔裡 3 檔回補**（SWBI、CHPT、ALVO）。

**觀察名單依產業（31 檔，≥ 25 門檻）：**

| 產業 | 檔數 | 名單 |
|---|---:|---|
| Industrials | 8 | EXPO、GPGI、**LTM（EP）**、PRG、RHLD、**RYAAY（EP）**、**VLRS（EP）**、WWD |
| Healthcare | 7 | ATRC（EP）、**EW**、FENC、PEPG、RYTM、TFX、VCEL |
| Technology | 7 | BILL、DOCU（EP）、IBEX、PD（EP）、PUBM、WLTH（EP）、YMM |
| Consumer Cyclical | 6 | HTHT、LIND、SFIX（EP）、SKY、VIK、VVV |
| 其他 | 3 | CLX、DIS、XHG（EP） |

**解讀：**
- **醫療群聚解散：17 → 7。** 但拆開看並不全是破線：6 檔是「觸發後守 5 日」畢業（REGN、IDXX、LH 等都屬此類），破線的是小型生技與醫材（TGTX、SUPN、TMDX、AZTA）。**這次群聚的結局是「一半成功突破、一半在大盤殺盤週被洗掉」**——比 8/29 金融、9/09 能源兩次都好，但仍然不構成覆蓋池調整的理由（兩個方向都不行）。
- **沒有任何產業超過 26%**（Industrials 8/31）。Industrials 內部是三個不相關的故事：航空（油價）、國防零件（WWD）、工程服務（EXPO、RHLD）——**不是主題**。
- **應用軟體 6 檔（BILL、DOCU、PD、PUBM、WLTH、YMM）**：在覆蓋池 saas 群組週跌 5–19% 的同一週，小型應用軟體在整理或跳空。值得記下，**下週若持續再看**；目前規模不夠也沒跑四道。
- **觀察名單仍然沒有任何一檔 AI 硬體**——第五週。

**評分最高：** WWD 43% BUY（航太零件）、XHG 40% BUY（EP，$2.56 小型股）、LTM 34% BUY。

**跟覆蓋池的交叉：** 只有 **EW**（距觸發 −2.0%，已追蹤 10 天，再 5 天未觸發就 stale）。

---

## 6. 量化排序（`analyze.sh all`，0 錯誤）

| 代號 | 訊號 | 分數 | 備註 |
|---|---|---:|---|
| **CEG** | BUY | **54%** | 上週 46%；營收 +45%（Calpine）；**12/18 的 264 put 深度價內** |
| 3711、**DELL** | BUY | 53% | DELL：量化看不到 Nscale 的 $2.54B 租約 |
| 3037 | BUY | 52% | 營收創高、週跌 23% |
| FSLR | BUY | 51% | Fwd P/E 6.2x；2026 指引疲弱、2027 是復甦年的賭注 |
| CRM、6669 | BUY | 50% | CRM 上週 62% → 50% |
| VRT 49%、NVDA 47%、WDC 46% | BUY | | NVDA 7.7x 不可用 |
| MORN、3044、AAOI、**PL**、BE | BUY | 45% | PL：虧損收窄的分母效應 |
| SMCI、VST 44%；LITE、PCTY、3260 43%；ANET、AMD 42%；2317 41%；DDOG 40% | BUY | | |
| LLY 38%、MU 37%、2330 36%、OKTA 35%、**MDT 34%**、**MSFT 34%**、APP 33% | BUY | | MSFT 44% → 34%、MDT 37% → 34% |

**墊底：** SNOW 0%、UBER 0%、2308 1%、3008 1%、5483 1%、GOOGL 2%、6488 2%、HOOD 3%、PGNY 4%。

**分數的盲點本週特別明顯：** 前三名裡的 DELL 是本週融資鏈最直接的受害者；CEG 的高分建立在資料中心電力需求上，而那正是 Nscale 停工打到的敘事。**量化分數看的是已入帳的數字，這週的風險全在還沒入帳的合約上。**

---

## 💵 選擇權收租候選

> 篩選邏輯：量化分數 × 年化權利金殖利率（30Δ，約 30 天到期）。
> 只列「看好、且波動大到權利金值得收」的名字。非投資建議。
> 美股全部 `SRC = IV`（無 `HV*`）；台股是 HV20 理論值。

### 先檢討：部位現在在哪

**11/15 批 + 11/21 批（12/18 到期，還剩 5 個交易日）：**

| 代號 | 履約價 | 12/11 收 | 緩衝 | 狀態 | 上週 |
|---|---:|---:|---:|---|---:|
| **CEG** | 264 | 225.93 | **−14.4%** | 🔴 幾乎確定被指派 | −6.0% |
| **DDOG** | 170 | 165.35 | **−2.7%** | 🔴 價內 | +9.7% |
| **BE** | 173 | 175.94 | **+1.7%** | 🟡 貼線 | +24.6% |
| 3037.TW | 638 | 604 | −5.3% | 🔴 價內（理論值；12/14 盤中 620） | +11.3% |
| COHR | 198 | 255.83 | +29.2% | ✅ | +23.4% |
| ALKS | 44 | 53.45 | +21.5% | ✅ | +20.8% |
| PCTY | 164.5 | 180.05 | +9.5% | ✅ | +13.4% |
| LLY | 1,290 | 1,374.86 | +6.6% | ✅ | +10.4% |

**11/28 批：** WDC 320 CC（12/24）——現價 303.89、價外 5.3%，大概率到期作廢、保留現股。CRWD 200 SP（12/31）——231.40，+15.7% ✅。
**12/07 批（1 月到期）：** **MSFT 430 SP——439.91，+2.3%**；**MDT 90 SP——91.30，+1.4%**。兩筆都在一週內從 4–5% 緩衝縮到 2% 左右。

**已被指派的股票：**

| 代號 | 成本 | 12/11 收 | 未實現 | 上週 |
|---|---:|---:|---:|---:|
| WDC | 320 | 303.89 | −5.0% | −1.4% |
| MU | 820 | 756.75 | **−7.7%** | −11.3% |
| CRM | 240 | 164.55 | **−31.4%** | −24.9% |
| SNOW | 310 | 265.00 | −14.5% | −5.4% |
| PL | 12 | 11.85 | −1.3% | −5.8% |
| 3026.TW | 690 | 353 | −48.8%（理論值） | −39.2% |

**12/18 到期的處理：**

- **CEG 264：** 接受指派。CEG 是覆蓋池量化第一（54%），Calpine 帶來的營收成長是已入帳的數字；**這就是「被指派也願意長抱」的那種名字**。但成本 264 vs 現價 226，未實現 −14%——指派後**不要急著在成本以下賣 CC**。
- **DDOG 170：** 兩條路——(a) 接受指派（量化 40% BUY、營收 +35%）；(b) 往後、往下滾到 1 月 155–160，收一點淨權利金。**建議 (a)**：DDOG 跌是跟著 saas 整體跌（−11%），不是本業訊號，而且 🆂 已經有 CRM、SNOW 兩檔被指派的部位在虧，滾倉只是延後決定。
- **BE 173：** 週跌 18%，是 Nscale 停工的直接受害者（資料中心燃料電池），而上上週的 SpaceX 報導到現在仍未經公司確認。**如果週五收盤前跌破 173，接受指派前請重新問一次「被指派也願意長抱嗎？」**——這筆 SP 開倉時的論點（AI 資料中心現場發電）本週正好受到質疑。
- **3037 638：** 理論值部位，價內。欣興基本面本週反而更強（見 2.3）。

**🅰 曝險：** 12/18 後 COHR 到期、CEG 變成現股、BE 和 3037 看結果——SP 形式的 🅰 會從 5 筆（含 MSFT）降到 1–3 筆，**但被指派的 🅰 現股會增加**（CEG 一定、BE 可能）。曝險沒有消失，只是從期權換成股票。

### 本週候選

**相關性標註：** 🅰 AI（含 AI 電力與受 OpenAI 直接影響的大型科技） ｜ 🆂 SaaS ｜ 🅷 醫療

| 代號 | 策略 | 量化分數 | IV | 30Δ 履約價 | 年化殖利率 | 相關 | 備註 |
|---|---|---:|---:|---:|---:|---|---|
| **PCTY** | **Sell Put（12/18 到期後續做）** | 43% | 39% | ~170 | 28% | 🆂 | **💰 IV/HV 1.24**、HV%ile 28——權利金相對實際波動是貴的，波動本身卻在低檔。saas 群組週跌 5–19%，PCTY 只跌 3.5%；人資／薪資軟體跟 AI 融資鏈無關。164.5 的 put 到期後接著做 1 月 |
| **LLY** | **Sell Put（12/18 到期後續做）** | 38% | 33% | 1,320 | 24% | 🅷 | **💰 IV/HV 1.27**、HV%ile 13。現有 1,290 put 緩衝 6.6% 會到期；續做 1,320 等於把履約價往上挪 2%。🅷 唯一的 💰 名字 |
| ANET | Sell Put（**條件式**） | 42% | 61% | 175 | 48% | 🅰 | 本週唯一有「正面新證據」的 🅰：AVGO 上修 FY27 AI 指引，ANET 與 AVGO 同一批大型雲端客戶，週跌只有 3.3%。IV/HV 0.80（不是 💰）。**條件：12/14 ORCL 財報沒有引發第二輪 neocloud 殺盤、且 12/18 後 🅰 的 SP 降到 2 筆以下** |

**刻意不列（INCOME 高）：**

- **台股全部（3037、3044、3711、6173、3026、6669、2408、2492、3260、2317、2330）：** HV%ile 73–96，被兩週大跌灌出來的理論殖利率；NVDA「只租不賣」的細節未公布；外資仍在撤。**台股收租繼續暫停（第二週）。**
- **AAOI（50.6）、OKLO（41.6）、LUNR：** 毛利率為負或尚無營收，不符合長抱條件。
- **BE（37.9）：** 已有 173 SP 貼線；本週論點受挫。
- **DELL（33.5，量化 53%）：** 上週延後的條件是「看完 ORCL 財報」，但這週新增了**具名、具金額**的客戶信用曝險（Nscale $2.54B 租約）。**再延後，直到 Nscale 的 Q1 融資有結果。**
- **SMCI（36.4）、VRT（30.7）、LITE（31.4）、AMD（24.4）：** 🅰 同因子；VRT 是 Nscale 直接受害者；AMD 有 OpenAI 6GW 合約，正在融資鏈上；LITE 是 MRVL 併購標的。
- **WDC（31.9）、MU（24.7 ⚠E 12/17）、CRM（16.2）、PL（28.1）：** 手上已有現股。
- **NVDA（26.3）：** 四道暫停，理由本週增加（$118B 擔保）。IV/HV 0.49——IV 62% 遠低於 HV20 126%，**權利金相對實際波動非常便宜**，即使沒有暫停也不划算。
- **FSLR（20.4，量化 51%）：** 2026 指引大幅低於預期後的復甦賭注、政策驅動；第二週不列，理由同上週。
- **DDOG（20.3）、CEG（18.7）：** 現有部位價內。
- **OKTA（20.2）、APP（18.5）：** OKTA 週跌 14% 跟著資安回吐；APP 週漲 16% 找不到催化劑——**不在原因不明的大漲後賣 put**。

**本週重點：** 這是一個**整理部位、不擴張**的週。12/18 有三筆要處理，被指派的 🅰 現股會增加；新開倉只做 **PCTY 與 LLY 續做**——兩檔都是 💰（權利金偏貴）、都跟 AI 融資鏈無關、都已經在手上滾了一個月。**DELL 分數第三但第二週延後**：上週是「客戶的營收」，這週變成「客戶的融資」，風險越來越具體。

**本週不建議收租：** MDT（21%，已有 90 的 SP 貼線）、MORN（25%、💰、規模小）、MSFT（29%，已有 430 的 SP 貼線）、RTX 💰（HOLD → 只能 CC，手上沒有現股）——**是因為已經有部位或沒有權利金，不是因為不看好**。

---

## 7. 工具修正

本週無程式修改。`analyze.sh all` 0 錯誤；美股選擇權全部 `SRC = IV`。

**上週的 NOC IV 異常：** NOC 本週量化 25% HOLD，低於 `--min-conf 0.30`，不在收租表上，**無法驗證是否重現**。`IV/HV > 3` 的 sanity check 仍是待辦，但沒有第二個案例前不改。

**執行時點注意：** 這次掃描在美西週日晚上執行，台股 12/14 已經開盤——yfinance 回傳了**台股盤中的部分 K 棒**。觀察名單上沒有台股，不影響追蹤；但 Stage 1 台股的 RS 計算用到了盤中資料。下次週末掃描應在台北時間週一 09:00 前跑完。

---

## 8. 覆蓋池調整

### ➕ 新增

無。觀察名單沒有任何產業超過 26%；應用軟體 6 檔先記下（見第 5 節）。

### ⏸ 維持

- **health 全部維持。** 醫療群聚從 17 檔掉到 7 檔，但 QM 訊號「兩個方向都沒有發言權」：當初加入 MDT、EW 的理由是四道檢查（TAVR 週期、手術量、管理層紀錄），這些本週都沒有新資訊。EW 仍在觀察名單上。
- **NVDA：四道檢查暫停。** 重啟條件一半達成（10-Q 已交），新增一條：**$118B 擔保中 neocloud 部分的信用狀況**（Nscale Q1 融資結果是第一個觀察點）。
- **DELL：** 不移除——量化 53%、營收 +103% 都是真的。但它在覆蓋池裡的角色從「AI 伺服器龍頭」變成「**neocloud 信用的晴雨表**」。

### ➖ 移除

無。

---

## 9. 下週觀察清單

| 日期 | 事件 | 看什麼 |
|---|---|---|
| **12/14（一）盤後** | **ORCL 財報** | RPO $664B 轉營收的速度、capex 與融資計畫、OpenAI 集中度 |
| 12/17（三）盤後 | **MU 財報** | 被指派部位（成本 820，現價 756.75）；HBM 與 2027 合約價 |
| 12/18（五） | **11/15、11/21 批到期** | CEG 264（指派）、DDOG 170、BE 173、3037 638 |
| 12/18（五） | 四巫日 | |
| 12/24 | WDC 320 CC 到期 | 現價 303.89，大概率作廢 |
| 12/31 | CRWD 200 SP 到期 | |
| 持續 | Nscale 融資、CRWV／Blue Owl 債務 | neocloud 信用是本月的主線 |
| 持續 | NVDA「只租不賣」正式說明 | 台灣 ODM 的客戶與帳期 |
| 持續 | OpenAI 對 WSJ 兩篇報導的回應 | |
| 2027/1 | MSFT 430、MDT 90 SP 到期 | 兩筆都只剩 1–2% 緩衝 |
| 2027/1 下旬 | MSFT、REGN 財報 | |

---

## ⚠️ 限制

- 掃描執行時台股 12/14 已開盤，台股資料含盤中部分 K 棒（見第 7 節）；本報告台股週漲跌一律用 12/11 收盤。
- NVDA 10-Q 的擔保數字來自二手報導（多家一致）與 SEC 文件索引，**未逐段讀原始 10-Q**。
- NVDA「只租不賣」為 Reuters 報導引述，公司未發正式聲明，實施範圍與時程不明。
- WSJ 的 OpenAI 營收與 GPT-6.2 Astra 客戶支出數字皆為單一來源報導；95% 只涵蓋三家客戶、一個模型。
- Nscale 園區容量各家說法不一（460MW／2GW／8GW），本報告不採用。
- META、APP 的週漲幅找不到明確催化劑。
- DELL 的 Nscale 曝險數字來自 Reuters 報導，DELL 未評論。
- 台股部位與殖利率都是 HV 理論值。
- 本報告由 Anthropic 的 Claude 協助撰寫；Nscale 停工的園區為 Anthropic 興建，文中只做事件描述。
- 量化分數看不到客戶信用、擔保、政策風險。

---

## 資料來源

**宏觀與市場**
- [Weekly Market Review: Fed Hike, SPY Under 200-Day (The Glass Desk)](https://theglassdesk.substack.com/p/weekly-market-review-dec-11-2026)
- [Week #50 — Market Update for December 7-11, 2026](https://atranicapital.substack.com/p/week-50-market-update-for-december-618)
- [#53 The Hike Wasn't the End of It (WoSS Capital)](https://wosscapital.substack.com/p/53-the-hike-wasnt-the-end-of-it)
- [Before the Bell: CPI came in as expected. Stocks fell 3% anyway](https://beforethebell1.substack.com/p/before-the-bell-evening-brief-cpi)
- [US stocks slide as CPI holds at 3.7%, AI capex in focus (GazeWire)](https://gazewire.com/economy/capital-markets/us-stocks-slide-as-november-cpi-holds-at-3-7-and-ai-capex-doubts-resurface)
- [November CPI In Line, but Stocks Plunge on Caterpillar Nscale Warning](https://www.narrowit.com/news/november-cpi-in-line-stocks-plunge-caterpillar-nscale-2026-12-10)
- [The Week that Was: No Hiding in Defensives (Navera Research)](https://naveraresearch.substack.com/p/week-that-was-no-hiding-in-defensives-december-13-2026)
- [Global Markets Close 12/11/26: Chips Bounce, Oil Craters](https://strategitz.substack.com/p/global-markets-close-121126-chips)
- [Tech Stocks Rebound Despite Dow Weakness (fnnews)](https://en.fnnews.com/news/202612120623461719)
- [LATAM Airlines Soars 10%, United Up 10% as Sinking Oil Prices Lift Airline Stocks (TIKR)](https://www.tikr.com/blog/latam-airlines-soars-10-united-up-10-as-sinking-oil-prices-lift-airline-stocks)

**NVDA 與融資鏈**
- [NVIDIA Form 10-Q, quarter ended Oct 25, 2026 (SEC)](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000101/nvda-20261025.htm)
- [Nvidia Is Now Guaranteeing Up to $105 Billion of OpenAI's Data-Center Leases (Yahoo Finance)](https://finance.yahoo.com/markets/stocks/articles/nvidia-now-guaranteeing-105-billion-165258770.html)
- [Nvidia's 10-Q: The bad, the ugly and what the market may be getting wrong (Investing.com)](https://www.investing.com/news/stock-market-news/nvidias-10q-the-bad-the-ugly-and-what-the-market-may-be-getting-wrong-5080045)
- [Nvidia's 10-Q: Five Answers and a Material Weakness](https://carryingvalue.substack.com/p/nvidias-10-q-five-answers-and-a-material)
- [Nvidia leads stock market sell-off (Yahoo Finance)](https://finance.yahoo.com/markets/article/stock-market-sell-off-wipes-15-trillion-off-wall-street-as-nvidia-sinks-to-november-low-185226768.html)
- [Nscale's Anthropic data center on hold as Nvidia's austerity bites (TechCrunch)](https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/)
- [Nscale pauses work on Anthropic's data centre and drops its Anyscale deal (TNW)](https://thenextweb.com/news/nscale-monarch-campus-pause-anthropic-anyscale-deal-ends)
- [Nscale pauses Anthropic data center, expects financing in Q1 2027 (StockAnalysis)](https://stockanalysis.com/news/nscale-pauses-anthropic-data-center-west-virginia/)
- [Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears (Bloomberg)](https://www.bloomberg.com/news/articles/2026-12-10/caterpillar-shares-drop-as-nscale-pause-raises-ai-trade-fears)
- [Caterpillar Stock Plunges 8% as an AI Data Center Hits Pause (24/7 Wall St.)](https://247wallst.com/investing/2026/12/11/caterpillar-stock-plunges-8-as-an-ai-data-center-hits-pause/)
- [Why Vertiv Plunged After Nscale Paused a Project (Kalkine)](https://kalkine.com/news/industrials/why-vertiv-holdings-nysevrt-plunged-on-the-sp-500-data-center-infrastructure-took-a-hit-after-nscale-paused-a-project)
- [Dell shares slide as Nscale financing woes put AI data center project on hold (The Star / Reuters)](https://www.thestar.com.my/tech/tech-news/2026/12/12/dell-shares-slide-as-nscale-financing-woes-put-ai-data-center-project-on-hold)
- [Dell's Nscale exposure comes into focus after construction pause (Finimize)](https://finimize.com/content/dells-nscale-exposure-comes-into-focus-after-construction-pause)
- [CoreWeave Stock Falls As A Builder Pauses (Trefis)](https://www.trefis.com/stock/crwv/articles/633677/coreweave-stock-falls-3-as-a-builder-pauses-who-s-next/2026-12-11)
- [Two reasons CoreWeave and other neocloud stocks fell on Monday (MarketWatch)](https://www.morningstar.com/news/marketwatch/20261207108/two-reasons-why-coreweave-and-other-neocloud-stocks-fell-on-monday)

**OpenAI / MSFT / ORCL**
- [OpenAI's Big Customers Are Pulling Back on GPT-6.2 Astra (24/7 Wall St.)](https://247wallst.com/investing/2026/12/12/openais-big-customers-are-pulling-back-on-gpt-6-2-astra-thats-a-problem-for-oracle-stock/)
- [Microsoft stock is getting crushed. OpenAI's slowdown may be to blame (Yahoo Finance)](https://finance.yahoo.com/markets/article/microsoft-stock-is-getting-crushed-openais-slowdown-may-be-to-blame-105251901.html)
- [Oracle Sets the Date for its Q2 FY2027 Earnings Announcement (Oracle IR)](https://investor.oracle.com/investor-news/news-details/2026/Oracle-Sets-the-Date-for-its-Second-Quarter-Fiscal-Year-2027-Earnings-Announcement/)
- [Oracle Earnings Preview Dec. 14: Stock Down 50% in 2026](https://thebayareabrief.com/articles/oracle-earnings-preview-fiscal-q2-2027-dec-14-stock-down-50-percent-capex-664-billion-backlog-openai)
- [Can Oracle Stock Hold $96.88 as Options Price a 17% Earnings Move? (TradingKey)](https://www.tradingkey.com/analysis/stocks/us-stocks/262337063-can-oracle-stock-hold-96-88-options-17-percent-earnings-move-december-7-2026-tradingkey)

**財報**
- [Broadcom beats on earnings and issues strong guidance as AI chip sales soar 245% (CNBC)](https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html)
- [Earnings call transcript: Broadcom tops Q4 2026 forecasts, lifts AI outlook (Investing.com)](https://www.investing.com/news/transcripts/earnings-call-transcript-broadcom-tops-q4-2026-forecasts-lifts-ai-outlook-93CH-5077811)
- [Broadcom Q4 Earnings Beat (Zacks)](https://www.zacks.com/stock/news/3043972/broadcom-q4-earnings-beat-on-ai-chip-and-software-strength)
- [Planet Labs Revenue Rises 32% to $107.1 Million](https://www.heygotrade.com/en/news/planet-labs-q3-fiscal-2027-earnings/)
- [Planet Labs (Benzinga)](https://www.benzinga.com/node/64068092)
- [Micron: a look at memory ahead of Q1 2027 earnings (S&P Global)](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/12/micron-a-look-at-memory-ahead-of-q1-2027-earning)
- [Micron Reports Dec. 17: The Memory-Cycle Number to Watch (Motley Fool)](https://fool.com/investing/2026/12/04/micron-reports-dec-17-the-memory-cycle-number-to-watch)
- [Ramageddon isn't over yet (Wccftech)](https://wccftech.com/ramageddon-isnt-over-yet-memory-makers-are-reportedly-fulfilling-only-60-of-orders-with-a-major-price-crash-unlikely-in-2027/)
- [First Solar's 2027 Outlook: $13.5 Billion Backlog (Motley Fool via now.solar)](https://now.solar/2026/11/25/first-solars-2027-outlook-13-5-billion-backlog-fueled-by-long-term-infrastructure-demand-the-motley-fool/)
- [First Solar 2026 Guidance Disappoints Wall Street Firms (Finviz)](https://finviz.com/news/331782/first-solar-inc-fslr-2026-guidance-disappoints-wall-street-firms-triggers-downgrades)
- [Constellation Energy Stock Forecast (Simply Wall St)](https://simplywall.st/stocks/us/utilities/nasdaq-ceg/constellation-energy/future)
- [Constellation Energy Earnings Fueled By Calpine And Data Center Demand (Trefis)](https://www.trefis.com/stock/ceg/articles/599381/constellation-energy-earnings-fueled-by-calpine-and-data-center-demand/2026-05-14)

**台股**
- [台股盤後分析 2026/12/11：重挫 2,066 點、138 檔跌停](https://vocus.cc/article/6b1bed78fd897800011e3fab)
- [【12/11 台股收盤】台股為什麼大跌？費半重挫、AI 融資添壓](https://www.pocket.tw/school/articles/article-mxioxa92/)
- [兩天各跌兩千點、外資五天賣1,299億](https://vocus.cc/article/6b1e0f94fd897800018a7ff9)
- [美台股週度市場總分析：AI 融資疑慮升溫、聯準會升息](https://vocus.cc/article/6b1e4901fd8978000195400c)
- [輝達晶片只租不賣 台鏈洗牌（工商時報）](https://www.ctee.com.tw/news/20261212700048-439901)
- [輝達海外AI設備只租不賣 台鏈「美國製造」戰略更重要了（聯合報）](https://udn.com/news/story/7240/9935351)
- [輝達拋AI設備只租不賣 林憲銘：影響再觀察](https://news.ustv.com.tw/newsdetail/20261212A017)
- [輝達重查出貨引發AI伺服器股賣壓！廣達「唯一正現金流」成抗跌護身符（經濟日報）](https://money.udn.com/money/story/5607/9924544)
- [欣興11月營收連9個月創新高！祭29億庫藏股、再砸891億擴產（風傳媒）](https://www.storm.mg/article/11189194)
- [供不應求 載板三雄2027續旺（工商時報）](https://www.ctee.com.tw/news/20261211700220-439901)
- [日月光11月營收月增7.2% 連五月創高（經濟日報）](https://money.udn.com/money/story/11162/9930759)
