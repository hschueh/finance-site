# 2026-11-07 週報 — 蓋不蓋得出來：這次崩跌不是利率，是選舉和 AI 專屬信用

**涵蓋期間：** 2026-10-24 ~ 2026-11-06，兩週（美股、台股都至 11/06 收盤）
**資料來源：** QM 全市場掃描（bigcap）+ 覆蓋池 76 檔量化（含 `--vol` 選擇權收租排名）+ 約 60 則產業 / 法說 / 分析師搜尋
**前情：** [2026-10-23 週報](2026-10-23-weekly-report.md) 建立「自己的現金流是正還是負」這個軸，並留下兩個待驗證的條件：GOOGL / MSFT 的自由現金流，以及醫療群聚能否連續兩週成立。兩個本期都有答案。

---

## 0. 本週三個結論

1. **這次崩跌用折現率解釋不通。** 11/5 S&P −4.4%、Nasdaq −5.5%、SOX −12.2%，當天 10 年期殖利率反而下降，整週 Brent −16.4%，HYG 幾乎沒動。真正的觸發點有兩個：**民主黨贏下兩院，並拿下德州、俄亥俄、喬治亞三州州長（合占美國規劃中資料中心 40% 以上）**，以及**AI 專屬信用利差爆開**（CoreWeave 5 年 CDS 一度 1,289bp，NVDA CDS 一個月 +76%）。過去三期建立的是久期、客戶資金來源、自身現金流三個軸，本期要加第四個：**蓋不蓋得出來**（第 2 節）。

2. **市場賣的是賣鏟子的人，付錢的人幾乎沒跌。** 5 日跌幅：WDC −28.0%、MU −22.0%、DELL −22.6%、VRT −21.4%，同期 GOOGL +1.8%、MSFT +1.7%、META −0.8%。10/23 的測試結果是：**GOOGL 單季 FCF 轉負（約 −$91 億），AMZN 近 12 個月 FCF 約 −$424 億，只有 MSFT 仍為正（+$186 億）**。「燒錢」已經是整個產業的事實，但股市這次沒有懲罰燒錢的人，懲罰是由信用市場執行的。**這修正了我們 10/23 的結論**（第 2.3 節）。

3. **財報沒有證偽 AI 需求，證偽要等別的東西。** VRT、ANET、AMD、COHR、FN、APP 全部 beat，DELL 手上有 $950 億 AI 積壓訂單。但賣壓不是在反駁這些數字，而是在定價 2027–28 年的案場和融資。真正的證偽訊號是**訂單取消、2 月的 2027 capex 指引、以及 11/19 ING 資料中心貸款的出價**，目前都還沒發生。另外 QM 觀察名單 28 檔、醫療 10 檔，連續第二週通過門檻。依上期約定跑完四道後，**ABBV 通過並納入 health 群，MDT 等 11/24 財報再決定**（第 5、7 節）。

---

## 1. 宏觀：殖利率降、油價跌，股市卻崩

| | 10/23 | 10/30 | 11/04 | 11/05 | 11/06 | 週變動（10/30→11/06） | 兩週 |
|---|---:|---:|---:|---:|---:|---:|---:|
| S&P 500 | 7,623.68 | 7,580.07 | 7,688.62 | 7,353.73 | 7,376.86 | −2.7% | −3.2% |
| Nasdaq | 25,955.34 | 25,437.00 | 25,736.51 | 24,315.00 | 24,579.43 | −3.4% | −5.3% |
| Dow | 52,215.16 | 51,770.31 | 53,356.12 | 51,523.06 | 51,285.73 | −0.9% | −1.8% |
| SOX | 10,779.46 | 10,688.80 | 10,268.65 | 9,011.14 | 9,390.25 | **−12.15%** | −12.9% |
| VIX | 19.45 | 19.42 | 16.61 | 28.18 | 25.64 | | |
| 10 年期殖利率 | 4.99 | 4.93 | 4.89 | 4.84 | 4.86 | | |
| Brent | 116.72 | 117.64 | 94.62 | 98.29 | 98.32 | **−16.4%** | −15.8% |
| HYG | 77.05 | 77.43 | 77.52 | 77.28 | 77.23 | −0.3% | |
| CRWV | 54.24 | 54.87 | 48.42 | 43.66 | 46.40 | −15.4% | −14.5% |
| 加權指數 | 46,041（10/22） | 45,211.83 | 42,948.91 | 41,574.72 | 39,701.64 | **−12.19%** | −13.8% |

- **Fed：** 10/28 維持 3.75–4.00%，投票 10 比 2。10 月非農 +16.5 萬（共識約 6 萬），失業率 4.1%，12 月升息機率約 77%。下次 FOMC 12/9，CPI 11/10。
- **油價：** 伊朗外交傳出進展，11/2 單日跌逾 6%，Brent 從 $117 回到 $98。油價這條通膨線本期是利多，但股市沒有領情。
- **高收益債 HYG 只跌 0.3%，CRWV 卻跌 15%。** 這正是本期的特徵：壓力集中在 AI 融資鏈，還沒擴散成全面信用事件。

### 1.1 台股：跌幅是美股的四倍，主因在籌碼

- 11/6 收 39,701.64（−4.51%），盤中低點 37,837，**盤中 −3,737 點創歷史最大點數跌幅**。盤中超過 500 檔跌停，收盤 53 檔。
- **外資 11 月前 5 個交易日賣超 NT$5,244 億**，今年累計 NT$2.89 兆，台積電連 21 個交易日賣超。投信連 19 日買超。
- 期貨淨空單 99,930 口，上市融資維持率 154.11%。**這個維持率離斷頭線（130%）還有距離**，融資清算可能還沒走完。
- 金管會研議穩定措施，台幣一度到 33.04。
- 11/6 美股反彈，台股仍下跌，是時差問題；**下週一要先看美股反彈有沒有傳導過來**。

**讀法：** 跌最多的是被動元件（3026 −32.7%、2492 −32.2%）、矽晶圓（6488 −32.3%）、ABF（8046 / 3037 −26.5%）、記憶體模組（2344 −26.7%）。這些是今年漲幅最大、融資最多的族群，跌幅和基本面變化不成比例，屬於**去槓桿**而不是論點破裂。但去槓桿期間也沒有買點訊號可言。

**Sources:** [investingLive FOMC](https://investinglive.com/central-banks/fomc-decision-oct-28/) · [24/7 Wall St 非農](https://247wallst.com/investing/2026/11/07/odds-of-a-december-rate-hike-jump-to-77-after-a-blowout-jobs-report/) · [CoinCentral](https://coincentral.com/nasdaq-ends-week-3-4-lower-despite-friday-tech-rebound-as-jobs-data-tops-forecasts) · [Yahoo/Reuters 油價](https://finance.yahoo.com/energy/articles/oil-data-centre-stocks-sink-023443660.html) · [CNA](https://www.cna.com.tw/news/afe/202611060230.aspx) · [理財周刊](https://www.moneyweekly.com.tw/ArticleData/Info/Article/260446) · [鉅亨](https://news.cnyes.com/news/id/6650428) · [Newtalk](https://newtalk.tw/news/view/2026-11-06/1069765)

---

## 2. 本週最重要的觀察：第四個軸——蓋不蓋得出來

### 2.1 11/5 發生了什麼

選舉結果公布後，市場一次重新定價美國資料中心的**興建可能性**：

- 民主黨奪回兩院，並贏得德州、俄亥俄、喬治亞州長。這三州合占美國規劃中新資料中心的 40% 以上。
- **德州 Gina Hinojosa 擊敗 Abbott**，競選時主張全面暫停興建資料中心，2027 年 1 月就任。但 Abbott 自己在 9/21 就已要求 TCEQ 暫停許可，所以這個趨勢**不分黨派**。
- 州長沒有單獨決定權，市縣也有權限，營造工會和地方官員可能反對全面禁令。**實際衝擊會比標題溫和，但不確定性是實在的**。
- 曝險案場：Stargate Frontier 1,820 MW、Nexus Hubbard 6,400 MW（多數供 Anthropic 使用）。
- Dan Ives 估計規劃中的 800–1,000 座美國 AI 資料中心**至少 10% 被取消，最多到 20%**，capex 成長高峰從 2028–29 年提前到明年。Meta 總裁 Dina Powell McCormick 公開說在美國蓋資料中心「會變得更難」。
- Data Center Watch 統計，第二季已有 45 件、約 $680 億的專案受阻。

11/5 個股（Yahoo 收盤計算）：MU −17.5%、WDC −17.4%、AMD −14%、VST −15.4%、GEV −11.5%、NVDA −9.3%、CEG −9.2%，GOOGL 只跌 1.6%。避險基金「連續數週積極賣出」（Nationwide 的 Hackett），高盛 Broad AI 籃子 10 月跌 15%、11/4 前已較高點回落超過 24%。**選舉是點火的火柴，部位擁擠才是燃料。**

### 2.2 信用：AI 專屬利差

| 指標 | 數字 |
|---|---|
| CoreWeave 9.625% 2032 債殖利率 | > 16% |
| CoreWeave 5Y CDS | 週四 1,289bp → 週五約 1,155bp |
| NVDA CDS | 一個月 +76%，約 139bp |
| AVGO / AMZN CDS | +49% / +44% |
| 10/29 以來 AI 債券發行 | 5 筆、$670 億（高盛） |
| 2026 hyperscaler 發債 | $2,960 億；高盛預估 2027 年 $4,400 億 + 專案債 $3,000 億 |
| BofA 預估 2027 AI 信用發行 | +31%，$6,850 億 |

Jefferies 的 Wood 說得很直接：「我們正在提高你信用卡的利率。」**ING 正在出售約 $5 億資料中心貸款（含 Stargate 部位），11/19 截止出價（僅見於搜尋摘要）**。這是今年少數能直接觀察到 AI 貸款市場價格的事件。

連 NVDA 的 CDS 都在動，代表市場開始把「客戶融資出事」算進供應商的信用。

### 2.3 10/23 測試的答案，以及我們要修正什麼

| | 單季營運現金流 | capex | FCF | 11/5 當日 | 5 日 |
|---|---:|---:|---:|---:|---:|
| **GOOGL** | $422.9 億 | $513.6 億 | **−$90.7 億** | −1.6% | +1.8% |
| **MSFT**（FQ1'27） | — | $394 億（現金） | **+$186 億** | | +1.7% |
| **AMZN** | — | $773 億 | **TTM −$424 億** | | |
| META（10/23 已報） | — | | **−$21 億** | | −0.8% |

- **GOOGL：** Cloud +103% 到 $307 億。2026 capex $1,950–2,050 億維持，2027「大幅」上升，具體數字 2 月才給。TIKR 彙整的共識 FCF：2026 −$180 億、2027 −$418 億。
- **MSFT：** Azure +48%，下季指引 49–50%。現金 capex $394 億低於預期的 $500 億，管理層承諾維持 FCF 為正。FY27 capex 約 $1,700 億（各來源範圍不同）。
- **AMZN：** AWS +39%，全年 capex 約 $2,200 億。

**上期說「如果 GOOGL / MSFT 也轉負，結論就從一家公司變成整個產業」。四家裡三家已轉負，條件成立。** 但價格的反應和我們的預期不同：

> **10/23 的結論是「市場現在懲罰燒錢」。這在股市只對了一半。** 這輪 hyperscaler 的 FCF 轉負，股價沒有被懲罰，懲罰由 CDS 和新債殖利率執行。股市反而賣出供應商。

邏輯（**這是推論，不是已驗證的事實**）：如果資料中心蓋不出來、或融資變貴，capex 會被迫下修。**對付錢的人，這是 FCF 改善；對賣鏟子的人，這是營收減少。** 同一個事件對兩邊的方向相反。

### 2.4 四個軸的現況

| 軸 | 問的問題 | 本期狀態 |
|---|---|---|
| 久期（10/10 前後） | 利率上升時誰受傷 | 本期不是主因，10Y 從 10/5 高點 5.31% 降到 4.86% |
| 客戶的錢從哪來（10/17） | 信用利差擴大時誰受傷 | **本期最重要**，neocloud 客戶占比高的供應商受傷 |
| 自身現金流（10/23） | 公司本身燒不燒錢 | 修正：股市不罰 hyperscaler，罰的是信用 |
| **蓋不蓋得出來（本期新增）** | 案場、電力、許可是否到位 | 德州 / 俄亥俄 / 喬治亞風險上升 |

**Sources:** [Fortune](https://fortune.com/2026/11/05/tech-stocks-are-suffering-the-biggest-selloff-since-covid-as-investors-see-premature-end-to-ai-datacenter-boom/) · [Yahoo 選舉](https://finance.yahoo.com/technology/ai/articles/ai-data-centre-stocks-fall-113933216.html) · [MIT TR](https://technologyreview.com/2026/11/04/1148043/texas-was-the-new-epicenter-of-the-ai-data-center-buildout-that-might-be-kaput) · [The Star](https://www.thestar.com.my/tech/tech-news/2026/11/05/texas-data-centers-face-uncertain-future-after-hinojosa-wins-governors-race) · [Korea Times](https://www.koreatimes.co.kr/world/20261104/trumps-midterm-drubbing-demonstrates-power-of-data-center-opponents) · [MLQ 信用](https://mlq.ai/news/december-fed-hike-odds-near-77-after-jobs-surprise-as-ai-selloff-pressure-moves-into-credit-markets/) · [Quartr GOOGL](https://quartr.com/events/alphabet-goog-q3-2026_3ebmqmdr) · [FourWeekMBA GOOGL](https://fourweekmba.com/ai-google-cloud-revenue-doubles-to-30-7b-as-capex-hits-51-4b/) · [AIWeekly GOOGL](https://aiweekly.co/alerts/alphabet-posts-1276b-q3-with-google-cloud-up-103-to-307b-as-2027-capex-set-to) · [FourWeekMBA MSFT](https://fourweekmba.com/ai-microsoft-azure-grows-48-as-free-cash-flow-falls-to-18-6b/) · [investingLive MSFT](https://investinglive.com/stocks/microsoft-sees-170bn-capex-in-fiscal-2027-but-says-it-will-stay-cash-flow-positive/) · [KuCoin AMZN](https://www.kucoin.com/blog/amazon-q3-2026-earnings-aws-growth-ai-spending) · [AIWeekly AMZN](https://aiweekly.co/alerts/amazons-aws-growth-hits-39-in-q3-as-capex-guide-jolts-stock)

---

## 3. 財報季：覆蓋池幾乎全面 beat

### 3.1 量化前五名的四道檢視

**3037.TW 欣興（55%，5 日 −26.5%）**
- **產業：** ABF 供給缺口是目前最明確的短缺之一。高盛估 2H26 缺 10%、2027 缺 21%、2028 缺 42%，Counterpoint 估 2027 缺 20%，上游 T-glass 由 Nittobo 占約 70%。
- **分析師：** 第三季營收後多數上調，目標價區間約 NT$1,200–1,500。美系外資看長約價到 2027 年底每季漲 10–15%。空方爭點是毛利率：預估從 27.2% 到 28.7% 不一，員工酬勞提列和追溯費用壓低了獲利。
- **法說：** 第三季營收 526.5 億，季增 22.8%、年增 54.9%。**沒有找到完整的第三季法說紀錄。** 訂單能見度「看到 2030 年」來自媒體轉述，應保守看待。
- **第四軸：** 2026 年擴產 40%。如果 capex 被迫下修，新產能開出的時間點會很尷尬。

**3711.TW 日月光（54%，5 日 −21.1%）**
- **法說（10/29）：** 營收 NT$2,441.61 億，季增 28%、年增 45%。封測毛利率 30.6%，管理層視為新基礎。EPS 6.13。
- **指引：** 先進封裝 LEAP 2026 年從 $37 億上修到 **超過 $40 億**，2027 年再翻倍。CPO 第四季量產，2027 年貢獻逾 $5 億。
- **管理層紀錄：** LEAP 目標今年多次上修，屬於保守指引再上修的類型。
- **風險：** capex 上修到 $115 億，**淨負債比 66%、現金流持續為負**，正好落在第三個軸上；另有台積電子公司競爭的問題。**未找到外資對這次法說的具體評等。**

**DELL（51%，5 日 −22.6%）**
- **最近財報（FQ2'27，9/1）：** 營收 $470 億 +58%，EPS $7.04 對共識約 $4.87。**AI 訂單 $609 億，積壓 $950 億**。全年營收指引從 $1,670 億上調到 $1,920 億，今年內已從 $1,400 億一路上修。
- **多方：** 積壓訂單遠超今年 AI 營收指引 $740 億，能見度高。
- **空方：** 客戶集中、neocloud 融資、AI 伺服器毛利被記憶體和 GPU 成本吃掉。本週賣壓反映的是「$950 億積壓裡有多少來自還沒拿到錢的客戶」。
- **下次財報：** Yahoo 顯示 11/24（上期寫 11/27，待確認）。

**WDC（50%，5 日 −28.0%）**
- **財報（FQ1'27）：** 營收約 $44 億 +55%，毛利率 58.1%，EPS $4.64。FQ2 指引營收 $51 億、EPS $5.80、毛利率 60–61%（Zacks 單一來源）。
- **產業：** HDD 三家寡占，HAMR 2027 上半年量產。管理層強調需求「擴展到 NeoCloud 和 AI Frontier Labs」，**這在 10 月是利多，到了 11 月變成信用曝險**。
- **檢討：** 上期寫「WDC 的分數最可信」，兩週後從 343.67 跌到 263.78（−23.2%）。基本面沒有變，但**分數無法反映部位擁擠和融資風險**，那句話下得太滿。

**DDOG（50%，5 日 −23.9%）**
- **財報（11/4）：** 營收 $12.0 億 +35%，EPS $0.81 對 $0.64。但 Q4 指引 $11.9–12.0 億，**隱含成長從 35% 降到約 26%**，11/4 當日 **−14.4%**。
- **關鍵細節：** CFO 說 Q4 指引把最大客戶的營收抓在**最低承諾額**，Q3 該客戶高於最低承諾；扣除該客戶，Q3 是加速的。KeyBanc 先前指出 OpenAI 是重大變數，營收最高可達 $3 億，但**公司沒有點名該客戶**。
- **判讀：** 這是「客戶的錢從哪來」在軟體層的第一個案例。**量化 50% BUY 有誤導性**，EPS 驚喜不會反映客戶集中度。

### 3.2 AI 基礎設施與光通訊

| 公司 | 財報 | 指引 / 重點 | 股價反應 |
|---|---|---|---|
| **VRT**（10/28） | 營收 $43.13 億 +61%，EPS $2.21 對 $1.83，有機訂單翻倍以上 | Q4 EPS $2.25；**將停止揭露訂單數字** | 當日 +16.5%，5 日 −21.4% |
| **ANET**（11/3） | $36.6 億 +58.5%，毛利率 64.0% | Q4 $39–40 億；Ullal 說成長受限於供給 | 約 +6%，5 日 +1.1% |
| **AMD**（11/3） | $133.8 億 +45%，資料中心 $85.5 億 +97% | Q4 約 $170 億；**2027 營收成長 > 80%**（Lisa Su） | 11/5 −14%，11/6 +11% |
| **COHR**（11/4） | $23.7 億 +50%，毛利率 40.6% | FY27 pro forma 成長 > 60%，年底前季營收 $30 億 | 11/6 +13.6% |
| **FN** | $14.7 億 +51%，資料中心 $7.77 億 +78% | 下季 $16–16.5 億 | 5 日 0.0% |
| **MCHP**（11/5） | $16.22 億 +42.2%，高於指引區間上緣 | 12 月季中值季減 1%；$5,300 萬一次性項目不重複 | 11/6 −10% |

**VRT 停止揭露訂單**值得標記：在需求最受質疑的時候拿掉最重要的領先指標，就算有管理層的理由，也會降低我們驗證論點的能力。

**Marvell 併購 Lumentum（11/2）：** 全股票，1 股 LITE 換 4.500 股 MRVL，EV 約 $1,150 億，LITE 股東持股約 1/3，預計 2028 上半年完成。MRVL −12.7%、LITE −18.6%。BofA 因稀釋下修，Bernstein 擔心融資和整合，Wedbush 質疑能否完成。**固定換股比意味 LITE 現在跟著 MRVL 走**，覆蓋池裡的 LITE 已不是純光通訊曝險（5 日 −35.9%）。

### 3.3 應用層與其他

- **APP：** 營收 $21.85 億 +55%，Q4 指引 $23.7–24.0 億遠高於共識 $22.5 億，股價單日約 +27%、5 日 +71%。CEO 把上季失誤稱為「自己的失誤」。**這回答了「待證」的一半**：財務反彈成立，但 AXON 模型的改善還是無法從外部觀察。維持待證。
- **UBER：** Gross Bookings $598 億 +20%，EPS $0.88 對 $0.90（受投資評價損失影響），Q4 指引正常，$7.5 億買回，年底前約 700 輛無人車。
- **PLTR：** 營收 $23.13 億約 +96%，全年指引上修到約 $85.3 億。
- **VST：** 2026 EBITDA 指引收斂至 $71–75 億，首次給 2027 年 $77–85 億，207 MW 20 年 PPA。**股價跌的是德州選舉，不是指引**（11/5 −15.4%）。
- **ALKS：** 營收 $4.80 億 +21.8%，GAAP EPS $0.09 受 Avadel 成本影響，全年指引維持。

**Sources:** [TIKR VRT](https://www.tikr.com/blog/nvidia-partner-vertiv-soars-as-orders-double-evolving-faster-than-ever) · [Trefis VRT](https://www.trefis.com/stock/vrt/articles/621787/what-is-next-for-vertiv-stock/2026-11-02) · [ANET 8-K](https://www.sec.gov/Archives/edgar/data/0001596532/000159653226000252/ex991q326-earningsrelease.htm) · [XTB ANET](https://www.xtb.com/en/market-analysis/arista-networks-shares-jump-6-after-earnings-revenue-growth-hits-its-highest-level-since-ipo) · [FXStreet AMD](https://www.fxstreet.com/news/amd-smashes-q3-consensus-on-97-data-center-growth-202611032140) · [Tradingpedia AMD](https://www.tradingpedia.com/2026/11/04/amd-soars-after-blowout-q3-results-and-upbeat-outlook/) · [Finviz COHR](https://finviz.com/news/415844/coherent-corp-reports-first-quarter-fiscal-2027-results) · [TIKR FN](https://www.tikr.com/blog/coherent-soars-6-as-fabrinets-51-revenue-jump-lifts-optics-stocks-ahead-of-earnings) · [TIKR LITE](https://www.tikr.com/blog/lumentum-sinks-19-on-115-billion-all-stock-marvell-deal-billed-as-once-in-a-generation) · [Light Reading](https://lightreading.com/ai-machine-learning/marvell-strikes-115b-deal-for-lumentum) · [Fool LITE](https://www.fool.com/investing/2026/11/02/why-lumentum-stock-fell-14-9-today/) · [MCHP IR](https://ir.microchip.com/news-events/press-releases/detail/1426/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027) · [Panabee MCHP](https://www.panabee.com/news/microchip-earnings-q2-2027) · [udn 欣興](https://money.udn.com/money/amp/story/5607/9760612) · [statementdog 欣興](https://statementdog.com/news/16325) · [LTN 欣興](https://ec.ltn.com.tw/article/breakingnews/5419263) · [股感 日月光](https://www.stockfeel.com.tw/?p=278484) · [富果 日月光](https://blog.fugle.tw/post/earnings-call-3711-2026-10-29) · [udn 日月光](https://money.udn.com/money/story/5607/9818955) · [TIKR DELL](https://www.tikr.com/blog/dell-booked-60-9-billion-in-ai-orders-this-quarter) · [Pulse2 DELL](https://pulse2.com/dell-technologies-q2-revenue-hits-record-47-billion-as-ai-server-backlog-reaches-95-billion-and-fy27-outlook-rises-to-192-billion/) · [Zacks WDC](https://www.zacks.com/stock/news/3014958/should-you-buy-hold-or-sell-western-digital-stock-after-q1-earnings) · [WDC 法說](https://www.earningswhispers.com/transcript/WDC/Q12027) · [Finviz DDOG](https://finviz.com/news/415590/datadog-reports-35-revenue-growth-to-12-billion-in-q3-2026-and-issues-full-year-guidance) · [GuruFocus DDOG](https://www.gurufocus.com/news/9170290/datadog-ddog-shares-fall-18-despite-strong-q3-results-and-mixed-guidance) · [Benzinga DDOG 法說](https://www.benzinga.com/news/26/11/62865245/datadog-q3-2026-earnings-call-transcript) · [KeyBanc DDOG](https://finance.yahoo.com/news/keybanc-flags-guidance-uncertainty-key-151101209.html) · [TIKR APP](https://www.tikr.com/blog/applovin-soars-27-on-record-q3-beat-as-ceo-calls-last-quarters-miss-our-own-foot-fault) · [UBER 8-K](https://www.sec.gov/Archives/edgar/data/0001543151/000154315126000039/uberq326earningspressrelea.htm) · [VST 8-K](https://www.sec.gov/Archives/edgar/data/0001692819/000169281926000023/vistra-20260930xearningsre.htm) · [ALKS](https://247wallst.com/cards/alkermes-q3-2026-earnings-alks-01m6gryft180kc2p82ewv24bbw)

---

## 4. 各產業簡評

| 群組 | 本週重點 | 論點狀態 |
|---|---|---|
| **bigtech** | 付錢的人抗跌；GOOGL FCF 轉負、AMZN TTM 深度為負；NVDA 11/17 財報 | 需求未變，**資金來源是新爭點** |
| **ram** | TrendForce Q4 一般型 DRAM 合約 +10–15%（上期引用約 20%，新資料較低），NAND +15–20%；現貨鬆動、合約仍有底；HBM 2027 售罄；5 日 −13~−28% | 基本面未破，**NAND 指標連漲 21 個月後首度持平**，要盯 |
| **tw** | 外資賣超主導；3711 法說很好仍 −21%；TSMC Q4 指引 $523–543 億，10 月營收約 11/10 | 論點未變，**去槓桿未完** |
| **abf** | Goldman 缺口 2027 年 21%；8046 / 3037 −26.5% | **本期跌幅和論點最脫節的一群**，但 2026 擴產 40% 是風險 |
| **aiinfra** | ANET 抗跌（+1.1%）；DELL / VRT 跌逾 21% | ANET > VRT > DELL（依客戶融資曝險排序） |
| **saas** | DDOG 指引揭露大客戶曝險；NET EP +17%；CRM、NOW 持穩 | 分化：看客戶集中度 |
| **optics** | COHR / FN 財報佳；LITE 被併購綁定 MRVL | COHR、FN 維持；LITE 性質已變 |
| **power** | 11/5 被德州選舉重擊，11/6 OKLO +22.7%、SMR +16.2%、VST +10.6% 反彈；FSLR 5 日 +15.3%（再生能源接手） | **第四軸的直接受害者**，VST 德州曝險最高 |
| **leo** | ASTS 11/9 財報（13 顆衛星對年底前約 45 顆目標）；11/6 大反彈；RKLB Q3 未找到 | 看 ASTS 執行力 |
| **defense** | Trump 提 2027 年 $1.5 兆，FY26 為 $9,010 億；**民主黨掌控國會後通過難度上升**；LMT −11% | 預算天花板下降 |
| **defsemi** | MCHP 超標但指引季減，11/5–6 兩日 −22.6% | 類比循環回升中，指引偏軟 |
| **passives** | 8 月以後沒有新的漲價資料；5 日 −20.8~−32.7% | **去槓桿**，需等新報價驗證 |
| **siwafer** | 環球晶 Q3 營收 148.71 億（Novara 火災影響），毛利率 20%，EPS 3.13；2027 漲價展望正面；5 日 −17~−32% | 論點未破，毛利率仍低 |
| **health** | PGNY +19.4%、ALKS +1.2%；**本期新增 ABBV** | 防禦資金流入 |
| **fins** | 補跑四道，見第 7 節 | **移除 VRTS**，保留其餘並改寫定位 |
| **aiapps** | APP +71%、UBER +5.1% | 應用層本期跑贏基礎設施 |

**Sources:** [tech-insider 記憶體](https://tech-insider.org/dram-record-high-nand-flat-21-months-october-2026/) · [TrendForce DRAM](https://www.trendforce.com/research/category/DRAM) · [Counterpoint ABF](https://counterpointresearch.com/de/reports/From-T-Glass-Crisis-Capacity-Erosion-The-Multi-Year-Substrate-Shortage) · [TechNews ABF](https://finance.technews.tw/2026/02/04/abf-carrier-board-supply-is-tight/) · [heygotrade 國防](https://www.heygotrade.com/en/blog/defense-stocks-outlook-2026/) · [TrendForce MLCC](https://www.trendforce.com/news/2026/08-04/news-across-the-board-30-price-hike-mlcc-price-surge-intensifies/) · [股感 環球晶](https://www.stockfeel.com.tw/?p=278909) · [TSMC 6-K](https://www.sec.gov/Archives/edgar/data/0001046179/000104617926000726/a3q26e_withguidancexfinal.htm) · [Finviz ASTS](https://finviz.com/news/413750/ast-spacemobiles-plunge-puts-launch-cadence-and-its-150-million-revenue-floor-on-trial)

---

## 5. QM 動能掃描：28 檔，醫療連續第二週居首

| | 10-03 | 10-17 | 10-22（週中） | 10-23 | **11-07** |
|---|---:|---:|---:|---:|---:|
| Stage 1 | 885 | 1,006 | 998 | 986 | **998** |
| Stage 2 候選 | 14 | 4 | 12 | 17 | **18**（突破 8、EP 10） |
| 觀察名單總數 | 18 | 11 | — | 31 | **28** |

**觀察名單依產業：** Healthcare 10、Technology 7、Communication / Industrials / Consumer Cyclical 各 3、Basic Materials / Consumer Defensive 各 1。**台股 0 檔。**

### 5.1 群聚判讀（≥ 25 檔，可解讀）

- **醫療 10 檔：** ABBV、MDT、DGX 是大型防禦股，SGRY、SLN、WAY、ETON、FLGT、IRWD、TMDX 是中小型。崩盤週還能留在名單上，本身就是相對強度的證據。
- **能源、金融群聚消失：** 上期的產險、區域銀行、能源大多已結束追蹤或破線（PBR、UFCS、CFFI、UVE 轉弱出場；DEC、KNTK、CIB 破線）。Brent 從 $117 回到 $98，能源退場合理。
- **科技 7 檔不是 AI 供應鏈：** FROG、NET、VRSN、GIB、PRTH、SKYA、WIT，偏軟體和 IT 服務。

**依 9/24 的規則，群聚只提名候選，不構成覆蓋理由。** 四道結果見第 7 節。

### 5.2 覆蓋池 × 觀察名單交集

**NET（EP，跳空 +17.4%，2.4 倍量，守 244.51）**是本期唯一交集。60 日報酬 −21%，屬於從低基期跳空的 EP。**AI 供應鏈大跌的同一週，軟體層的 EP 成立**，和「賣鏟子、不賣應用」一致。

### 5.3 觸發與踢出

- **觸發：** PRTH、GIC、ASH、MDT（+5.1%）、CNNE、BZ。
- **EP 新增：** FROG +27.3%、ETON +24.3%、NET +17.4%、TMDX +14.7%、ABNB +12.4%。
- **踢出：** 結束追蹤且守住的有 CERT、CRVL、ENGS、EXPO（突破）與 ROIV、ZLAB、CCI、RHI、AMT、STAK（EP）；失敗的有 JOYY、UFCS、PBR、CFFI、UVE（faded）、DEC、CIB、KNTK、PNTG（broken）、YMAT（filled）。
- **上期提到的電塔 REIT：** CCI、AMT 都守滿 10 日，算完成一次 EP。

**Sources:** `research/2026-11-07-qm-scan.md` · `data/qm/watchlist.json`

---

## 6. 覆蓋池量化排序（BUY ≥ 45%）

| 代號 | 群組 | 分數 | EPS 驚喜 | Beats | 營收成長 | 分析師目標價空間 | 5 日 % |
|------|------|-----|---------|-------|---------|---------------|------:|
| **3037.TW** | abf | **55%** | +52.7% | 3/4 | +54.9% | +96.3% (19) | −26.5 |
| 3711.TW | tw | 54% | +10.6% | 3/4 | +44.8% | +61.8% (18) | −21.1 |
| DELL | aiinfra | 51% | +43.1% | 3/4 | +57.7% | +79.6% (25) | −22.6 |
| WDC | ram | 50% | +13.2% | 3/4 | +55.5% | +132.5% (24) | −28.0 |
| DDOG | saas | 50% | +26.6% | 3/4 | +35.2% | +51.8% (47) | −23.9 |
| VRT | aiinfra | 49% | +21.4% | 3/4 | +61.2% | +84.6% (29) | −21.4 |
| NVDA | bigtech | 47% | +6.2% | 3/4 | +105.9% | +75.3% (58) | −8.8 |
| CRM | saas | 47% | +80.4% | 3/4 | +10.8% | +34.4% (53) | −6.8 |
| ANET | aiinfra | 47% | +11.1% | 3/4 | +58.5% | +46.4% (28) | +1.1 |
| BE | power | 47% | +38.2% | 3/4 | +138.1% | +63.8% (26) | −14.7 |
| AAOI | optics | 46% | +21.4% | 2/4 | +127.5% | +211.2% (5) | −27.4 |
| 2382.TW | tw | 45% | +15.9% | 3/4 | +105.6% | +48.0% (19) | −8.6 |
| ALKS | health | 45% | +128.0% | 3/4 | +21.8% | +25.8% (19) | +1.2 |

**讀表提醒：** 崩盤後，目標價空間和分數會**機械性膨脹**。前 6 名本週全部下跌超過 21%，目標價還沒來得及下修。WDC +132%、AAOI +211%（只有 5 位分析師）這種數字不應解讀為上行空間。**本週分數的訊息量比平常低**，表上比較可信的是 ANET（抗跌 + beat + 客戶是付錢的人）。

**墊底：** META 1%、6488 1%、3016 2%、LUNR 3%、2308 4%、3008 5%、HOOD 6%、GOOGL 7%、RKLB 9%。GOOGL 從上期的 48% 掉到 7%，META 連續兩期接近 0%，本期沒有逐項拆解分數掉落的原因；股價表現剛好相反，**又一個分數和價格脫節的案例**。

**估值（次要）：** MU 3.3x、2408 2.7x、WDC 6.5x、DELL 10.8x、NVDA 11.7x。這些數字反映的是市場在定價盈餘高峰，不是便宜。ANET 28.5x、DDOG 56.7x 較高。

---

## 💵 選擇權收租候選

> 篩選邏輯：量化分數 × 年化權利金殖利率（30Δ、約 27 天到期，12/4；ALKS 為 12/18）。
> 只列「看好、而且波動大到權利金值得收」的名字。非投資建議。
> 美股全部 `SRC = IV`，沒有 HV 代替值。資料是週末收盤後取得，實際成交價可能差幾個百分點。

| 代號 | 策略 | 量化分數 | IV | IV/HV | 30Δ 履約價（現價） | 年化殖利率 | 備註 |
|------|------|---------|----|------|------------------|-----------|------|
| **ANET** | Sell Put | 47% | 60% | 0.76 | 160（170.80，−6.3%） | **60%** | **首選**：財報已過，客戶是付錢的人，5 日 +1.1% |
| COHR | Sell Put | 41% | 92% | 0.82 | 175（192.81，−9.2%） | 85% | 財報已過，FY27 pro forma 成長 > 60%，履約價緩衝最大 |
| MU | Sell Put | 41% | 80% | 0.86 | 630（690.00，−8.7%） | 73% | HBM 2027 售罄、財報 12/23 在到期日後。**小部位**，見下方檢討 |
| WDC | Sell Put | 50% | 94% | 0.95 | 245（263.78，−7.1%） | 94% | 寡占 + 指引強，但客戶已擴及 NeoCloud，**小部位** |
| AMD | Sell Put | 40% | 71% | 0.66 | 415（449.04，−7.6%） | 68% | 2027 成長 > 80% 的指引是本季最強之一，但 IV/HV 0.66，權利金不足以補償實現波動 |
| NET | Sell Put | 38% | 71% | 0.89 | 250（268.75，−7.0%） | 63% | **QM 交集**：EP 守價 244.51，履約價略高於守價；被指派等於在 EP 支撐附近進場。本期未跑完四道，小部位 |
| ALKS | Sell Put | 45% | 51% | **1.66 💰** | 42.8（45.90，−6.8%） | 34% | 本表唯一 💰 且到期前無財報；12/18 到期，理論值（未取得履約價報價） |
| 3037.TW 欣興 | Sell Put | 55% | 74%（HV） | — | 666（727，−8.4%） | 60% | **理論值，實際成交可能差很多**；台股去槓桿未完，不建議現在做 |

**本週重點：** **崩盤後本來應該是賣方最好的時機，但這次不是。** 幾乎所有名字的 IV/HV 都低於 1，代表實現波動已經高於隱含波動，**權利金沒有補償你實際承受的波動**。殖利率看起來很高，只是因為波動本身很高。在 12/4 到期前，還有 CPI（11/10）、CoreWeave（11/12）、NVDA（11/17）、DELL（11/24）四個產業層級的跳空事件，個股自己沒有財報不代表沒有事件風險。**ANET 是風險報酬最乾淨的一檔，其餘建議縮小部位或等 VIX 回落。**

**10/23 候選的檢討（到期 11/20）。** 如果當時照做，現況是：

| 代號 | 履約價 | 現價 | 價外 / 價內 | 概估損益兩平 | 狀態 |
|---|---:|---:|---:|---:|---|
| WDC（上期首選） | 320 | 263.78 | 價內 17.6% | 約 305 | 浮虧約履約價的 13% |
| MU | 820 | 690.00 | 價內 15.9% | 約 793 | 浮虧約 12.6% |
| CRM | 240 | 213.65 | 價內 11.0% | 約 232 | 浮虧約 7.8% |
| SNOW | 310 | 275.88 | 價內 11.0% | 約 298 | 浮虧約 7.2% |
| PL | 12 | 12.55 | 價外 4.6% | 約 11.6 | 目前安全 |
| 3026.TW | 690 | 475.50 | 價內 31.1% | 約 656 | 浮虧約 26% |

**六檔裡五檔價內**，權利金（4 週約履約價的 3–5%）完全抵不過跌幅。教訓有兩個：一、**30Δ 的履約價只防得了一個標準差以內的跌幅，對產業級跳空沒有保護**；二、**上期的候選幾乎全押同一個因子**，分散只是表面。之後這個章節會標註候選之間的相關性。

**分數高但刻意降級：**
- **AAOI（INCOME 第一，年化 122%）：** 營業利益率 −0.5%、2/4 beats、只有 5 位分析師，5 日 −27.4%。**不列，被指派不會想長抱。**
- **BE（91%）：** 上期因 FCF 為負而不列，本期又加上信用環境惡化，維持不列。
- **VRT（73%）：** 財報好，但**停止揭露訂單**加上客戶融資風險，暫不列。
- **DDOG（57%）：** 最大客戶風險揭露後，看清楚再說。
- **LITE（69%）：** 固定換股比綁定 MRVL，交易的是併購案，不是公司本身。
- **MCHP（修正後 61%）：** 上一輪排名第一（166%）是**程式錯誤**，已修正，見「限制」。

**財報後再看（⚠E，到期前有財報）：** DELL（103%，11/24）、SNOW（79% 💰，12/2）、OKTA（86%）、NVDA（56% 💰，11/17）、CEG（50%）、CRM（44% 💰，12/2）、3044（49%）、2382（22%）。**NVDA 和 CRM 的 💰 是財報溢價**，不是白拿的錢；財報後若 IV 沒有完全回落，再評估 12 月或 1 月合約。

**本週不建議收租：** RTX（31%）、GD（21%）、NOC（18%）、2330（15%）殖利率偏低或接近門檻，多數也是分數偏低或防禦型。這些被排除是因為**沒有足夠的權利金**，不是因為不看好。

---

## 7. 覆蓋池調整建議

### 7.1 新增：ABBV（health 群）

**QM 只提供候選資格，以下四道才是理由。**

| 關卡 | 內容 | 結果 |
|---|---|---|
| **產業** | Skyrizi + Rinvoq 主導免疫領域，Humira 衰退（單季 −30%）已被完全吸收。J&J 口服 Icotyde（3 月獲批）是主要競爭，但 week 16 PASI 90 約 50% 對 Skyrizi 約 70%，AbbVie 表示 Icotyde 主要搶的是其他口服藥的份額。Skyrizi 專利到 2033 | ✅ |
| **分析師** | 多方：免疫雙藥維持 20% 以上成長、股息上調 5.5%。空方：約 20x 2026 EPS，小幅 beat 不夠，**Skyrizi / Rinvoq 能否維持 20% 成長**是核心爭點。可取得的分析師論述不多，只有 preview 和媒體摘要 | ⚠️ 來源偏薄 |
| **法說（10/30）** | Q3 營收 $174.04 億 +10.3%，調整後 EPS $3.82。FY26 營收指引提高 $2 億到 $678 億，EPS $13.95–13.99；Q4 營收 $184 億。免疫全年 $349 億（Skyrizi $218 億、Rinvoq $103 億） | ✅ |
| **管理層** | 2027 雙藥目標從 $270 億上修到約 $310 億（+$40 億），全年多次小幅上修，屬於保守再上修型 | ✅ |

**結論：納入 health 群。** 它和目前覆蓋池的主要風險幾乎不相關（不靠 AI capex、不靠信用市場、不靠資料中心許可），**是覆蓋池裡第一檔大型非 AI 的現金流型藥廠**。估值約 20.9x（291.31 ÷ FY26 EPS 指引中值 13.97）僅作交叉檢查。風險是 Skyrizi / Rinvoq 集中度。

### 7.2 暫緩：MDT

- **有利：** 心臟消融 +88%，FY27 有機成長指引從 6.75–7.25% 上調到 7.25–7.75%，Hugo 目標年底前 250 台。
- **不足：** EPS 指引只把下緣提高 4 美分（$5.94–6.00），Q2 EPS 指引 $1.32–1.34 低於共識 $1.35；MiniMed 分拆尚未完成（各來源對進度描述不一）；可取得的分析師論述多半過時；**11/4 的 +6.2% 找不到催化劑**。
- **決定：** 第二季財報 11/24 就在兩週後，**看完再決定**。MDT 本週已觸發突破，但依規則這不是理由。

### 7.3 fins 群複查（上期欠的）

| 名字 | 複查內容 | 決定 |
|---|---|---|
| **VRTS** | AUM 從 6/30 的 $1,522 億降到 9/30 的 $1,414 億（−7.1%），10 月還有約 $70 億委外終止；Q1 / Q2 淨流出 $84 億 / $56 億；量化 0/4 beats，EPS −9%。主動型股票基金長期流出，看不到利率受益邏輯 | **移除**（基本面原因，非 QM；Q3 完整財報未取得） |
| **OWL** | FRE $4.27 億 +14%，但 OCIC 贖回申請 16.8%、科技基金 OTIC 39%，皆受 5% 上限約束，股利預計到 2027 年都超過盈餘 | **保留，定位改為私募信用壓力指標** |
| **HOOD** | 營收 $14.2 億略低於預期，加密收入 −55%，平台資產 $3,959 億 | 保留，待下季 |
| **MORN** | 營收 +8.9%、營業利益 +31%、調整後 EPS +36.5%、FCF $1.55 億 | 保留，**這群裡基本面最好** |

**結論：** fins 群當初「利率受益」的論點沒有通過複查。除了 MORN，這群的表現主要由加密和私募信用驅動，和利率關係不大。群組保留，但已更新 `data/coverage.json` 的說明。

### 7.4 其他

- **不移除任何 AI 供應鏈名字。** 跌幅再大都是價格訊號，產業論點本期沒有被財報證偽。
- **LITE 說明更新：** 已併入 MRVL 換股案，到 2028 上半年完成前都跟著 MRVL 走。
- **APP 說明更新：** Q3 反彈，仍維持待證。

**判準更新（本期建立）：** 第四個軸「**蓋不蓋得出來**」。另外修正第三個軸：FCF 轉負由**信用市場**懲罰，股市則視 capex 方向而定，**capex 被迫下修反而對付錢的人有利、對供應商不利**。

**Sources:** [ABBV Q3 Goldesel](https://goldesel.de/aktien/news/abbvie-aktie-q3-beat-hebt-gewinnprognose-und-dividende-an) · [ABBV 法說](https://www.thecerbatgem.com/2026/10/30/what-abbvie-abbv-said-on-its-q3-earnings-call.html) · [Hudson Labs](https://www.hudson-labs.com/research/abbvie-q3-2026-earnings-preview-abbv-results-and-outlook) · [MarketBeat ABBV](https://www.marketbeat.com/originals/abbv-stock-250-may-be-the-new-floor-after-beat-and-raise-quarter/) · [Fierce Pharma](https://www.fiercepharma.com/pharma/abbvie-outlines-immunology-superstar-skyrizis-defense-against-new-jj-competition-icotyde) · [TIKR Skyrizi](https://www.tikr.com/blog/abbvies-next-skyrizi-catalyst-lands-this-fall-heres-whats-at-stake-for-the-stock) · [rallies ABBV 2027](https://rallies.ai/news/abbvie-raises-2027-skyrizirinvoq-sales-outlook-by-4b-projects-high-single-digit-growth) · [Benzinga MDT](https://www.benzinga.com/markets/earnings/26/09/61551020/medtronic-unleashes-780-million-deal-spree-after-strong-quarter) · [MDDI MDT](https://www.mddionline.com/cardiovascular/medtronic-raises-guidance-again-as-heart-device-demand-surges) · [Yahoo MDT](https://finance.yahoo.com/healthcare/articles/medtronic-raised-outlook-heart-devices-231801427.html) · [MarketBeat MDT FQ1](https://www.marketbeat.com/instant-alerts/transcript-medtronic-q1-earnings-call-highlights-2026-09-01/) · [capital.com VRTS](https://capital.com/en-ke/news/virtus-posts-preliminary-sept-30-aum-of-141-4-billion) · [VRTS Q2 8-K](https://www.sec.gov/Archives/edgar/data/0000883237/000088323726000041/docq22026earningsrelease.htm) · [Panabee OWL](https://www.panabee.com/news/blue-owl-capital-earnings-q3-2026-report) · [AlphaMaven OWL](https://alpha-maven.com/story/alpha/blue-owl-redemption-requests-ease) · [Decrypt HOOD](https://decrypt.co/382004/robinhood-misses-q3-earnings-crypto-prediction-markets) · [MORN 8-K](https://www.sec.gov/Archives/edgar/data/0001289419/000128941926000056/exhibit991-pressrelease_09.htm)

---

## 8. 下週觀察清單

| 日期 | 事件 | 為什麼重要 |
|------|------|-----------|
| 11/9 | ASTS、CEG 財報 | ASTS 衛星部署進度；CEG 談資料中心 PPA 和選舉影響 |
| 11/10 | **CPI** + TSMC 10 月營收 | 12 月升息機率 77%；TSMC 9 月 NT$5,118.6 億為基準 |
| 11/12 | **CoreWeave 財報** | AI 信用的核心；CDS 1,155bp、債殖利率 16% |
| 11/17 | **NVDA 財報**（Yahoo 顯示 11/17，部分來源 11/18） | EPS 共識 $2.47；重點是客戶融資和 2027 能見度 |
| 11/19 | **ING 資料中心貸款出價截止** | 少數能直接看到 AI 貸款市場定價的事件 |
| 11/24 | DELL、MDT 財報 | DELL 的 $950 億積壓有沒有取消；MDT 決定是否納入 |
| 12/9 | FOMC | 升息是基準情境 |
| 2 月 | **GOOGL 2027 capex 數字** | 第 2 節論點的關鍵驗證 |
| 持續 | 台股：金管會措施、台幣 33 關卡、融資餘額 | 去槓桿何時結束；40–41K 站回、42K 以上才算假跌破（技術派頸線 39,500–40,000） |
| 持續 | 德州政策、資料中心取消案 | 第四軸的實際進展 |

**會讓我們改變看法的訊號：** hyperscaler 下修 capex 指引、DELL / VRT 客戶取消訂單、TrendForce 的合約價轉跌。**都沒發生前，AI 需求論點不算被證偽。**

---

## ⚠️ 限制

- **選擇權程式錯誤（本期修正）：** `scripts/vol_metrics.py` 取市場報價時，只找最接近理論履約價的掛牌履約價，沒有檢查是否價外。MCHP 兩天跌 22% 後，12/4 到期最接近理論履約價（53.83）的掛牌履約價是 63（現價 58.35），因此拿到價內 put，**年化殖利率被算成 166%（含內含價值），INCOME 名列第一**。已加上 `is_otm` 檢查並補測試，修正後為 61%，排到第 28 名。檢查放在共用流程，所有名字都適用；本期其他美股排名沒有明顯變動。
- **兩週報告：** 上一份週報在 10/23，本期涵蓋兩週。
- **DDOG 當日跌幅：** GuruFocus 寫 −18%，Yahoo 收盤 −14.4%，以收盤為準。MU 11/5 媒體寫約 −14%，收盤計算為 −17.5%，同樣以收盤為準。
- **單一或薄弱來源：** ING 貸款出售僅見於搜尋摘要（WebFetch 失敗）；WDC FQ2 指引只有 Zacks；欣興毛利率各家預估不一致，且未找到第三季法說完整內容；日月光未找到外資評等；ABBV 分析師論述偏薄。
- **未找到：** LITE 的 11 月財報、VRTS Q3 完整財報、PGNY / LNTH Q3、RKLB Q3、MDT 11/4 上漲原因。
- **各來源有差異：** 2026 年 FY27 MSFT capex 範圍不一，TrendForce Q4 DRAM 漲幅與上期引用不同，HOOD 營收年增率也不一致。
- **未採用的傳聞：** Intel −29%（單一部落格）、「Microsoft 終止 Oracle 租約」（僅 Substack）、$13.2 兆 / $2.5 兆損失標題（口徑不同）。
- **第四軸的因果推論**（capex 下修對付錢的人有利）是我的解讀，尚未被任何公司的指引驗證。
- 崩盤後量化分數因目標價空間機械性膨脹，本期參考價值較低。
- 選擇權殖利率是週末收盤後估算，台股是 HV 理論值。
- 不構成投資建議。
