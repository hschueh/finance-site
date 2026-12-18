# 週報 2026-12-18 — 融資鏈拿到第一批答案：CRWV 拿到投資級貸款、ORCL 財報優於預期、NVDA 的 $500B 融資框架傳出第一筆。SOX 週漲 11%，12/18 到期的部位只有 3037 被指派。MU 和南亞科讓記憶體轉弱

> 資料截至：美股 **12/18（五）收盤**、台股 **12/18（五）收盤**（掃描在台北時間週六清晨執行，台股是完整 K 棒）。選擇權資料為美股週五收盤報價（四巫日）。
> 非投資建議。
> **利益揭露（本週特別重要）：** 本報告由 Anthropic 的 Claude 協助撰寫。Anthropic（ANT）已上市，**12/21 將納入 Nasdaq-100**；本週 NVDA 單日 +11.8% 的主因之一是「Anthropic 洽借約 $17B 購買 NVDA 晶片」的報導。文中提到 Anthropic 一律只作為市場事件描述，**不對 ANT、或以 Anthropic 為催化劑的任何標的做投資判斷**，也不把 Anthropic 相關消息當作 NVDA 四道檢查的證據。

---

## 0. 三個結論

1. **融資鏈拿到第一批正面答案，AI 硬體一週反彈。** CRWV 12/14 簽下 **$4.3B 投資級評等的延遲提款定期貸款**（Fitch A−、Moody's Baa1，SOFR+300bp），BofA 認為大致補足它 2027 年的資金需求；ORCL 營收 +38% 優於預期、上調 EPS 指引；JBL 把 FY27 AI 營收指引拉到 **$27.6B（+92%）**；報導指 NVDA 去年 8 月宣布的 **$500B 第三方融資框架出現第一筆**（借款方是 Anthropic，見利益揭露）。SOX **週漲 11.2%**、Nasdaq +5.5%、S&P +3.3%（12/17 單日 +3.2%，年內第二好的一天），VIX 從 23.3 降到 **17.4**。**但問題沒有消失，只是換了形式：** ORCL 單季 capex $31B（預期約 $20B）、RPO 首次季減（$664B → $638B），NVDA 從「替客戶擔保租約」走到「替客戶安排貸款」——**風險在往 NVDA 的資產負債表集中，不是在消失。** Nscale 的融資仍要等 2027 Q1。
2. **記憶體是本週唯一的逆風：MU 財報後跌、南亞科 capex 暴增 3.34 倍。** MU FQ1 營收約 $63.6B、EPS $39.93 都創新高，HBM 2027 年已售罄，股價卻在週五跌 6.2%（「好消息出盡」，加上管理層提到出口管制、資料中心融資、消費端疲弱）。同一天南亞科董事會通過 **2027 年 capex 上限 3,028 億（今年 697 億）**，台股記憶體與 PCB 材料大跌（2344 跌停、2408 −9.0%、8046 −6.3%）。**這是供給面訊號：上週引述的 TrendForce「2028 年下跌機率上升」這週有了具體的產能數字。** 加權指數週漲 4.4%（38,437），但 12/18 盤中漲逾千點、收盤只剩 170 點。
3. **收租：12/18 到期批漂亮收尾——CEG 264（上週 −14%，收 273.67）、DDOG 170、BE 173 全部價外作廢**，只有 **3037（638，收 633）理論上被指派**。WDC 的 320 CC（12/24）幾乎確定被叫走（現價 365.10）。**本週新開：RTX（💰、國防、跟 AI 無關）、LLY 與 PCTY 續做、PL 已持有股票改做 covered call**；**🅰 只加一筆條件式的 CEG 260。** QM 觀察名單 35 檔；**本週修正了 EP 偵測的一個 bug**（開高走低、當天就回補的跳空被當成 EP，見第 7 節）。

---

## 1. 宏觀

| 指標 | 12/18 收 | 週變化 | 解讀 |
|---|---:|---:|---|
| S&P 500 | 7,301.33 | **+3.3%** | 12/15 6,893 為低點；12/17 +3.2%；距 10 月高點約 −6.6% |
| Nasdaq | 24,888.18 | **+5.5%** | 仍比高點低 11% 以上（修正區間） |
| SOX | 10,194.41 | **+11.2%** | NVDA、AMD 12/17 單日近 +12% |
| VIX | 17.39 | 23.25 → 17.39 | 12/15 盤中 25.4 |
| 10Y | 4.98% | **+10bp** | 股債同向：反彈是風險偏好回來，不是降息預期 |
| Brent | ~$88 | +4.1% | 上週因伊朗停戰預期急跌，本週回升 |
| 加權指數 | **38,437.38** | **+4.4%**（+1,623 點） | 12/15 收 36,102（盤中跌破 35,000）；12/18 外資買超 207 億 |

**一週時間線：**

| 日期 | 事件 |
|---|---|
| 12/14（一） | **CRWV 完成 $4.3B 投資級貸款**；NVDA 跌到 52 週新低 123.62；ORCL 財報（盤後） |
| 12/15（二） | **ORCL +10%**；S&P 跌到本週低點 6,893；台股收 36,102；川習會（Doral）晚宴 |
| 12/16（三） | 北京公布會談紀要：**川普表示願意出口更多晶片**（美方未證實）；**Bloomberg：Anthropic 洽借約 $17B 買 NVDA 晶片**；**JBL 財報 +23%**；**ALKS +27%**（嗜睡症藥物二期數據） |
| 12/17（四） | **S&P +3.2%、Nasdaq +4.1%、道瓊 +1,057 點**；NVDA +11.8%；Lutnick 參議院作證晶片走私；**MU 財報**（盤後 −6%）；大摩：NVDA 出租用機櫃將直接委託鴻海、緯創 |
| 12/18（五） | 四巫日；MU −6.2%；**南亞科 2027 capex 3,028 億**；台股記憶體／PCB 重挫；ANT 創新高，12/21 納入 NDX |

---

## 2. 本週主題

### 2.1 融資鏈：從「借不到」到「借得到，但是誰借的」

過去五週的 AI 賣壓位置，本週第一次出現反轉：

| 週 | 位置 | 事件 | 方向 |
|---|---|---|---|
| 11/21 | 花錢的人 | NVDA 會計／治理調查 | ↓ |
| 11/28 | 借錢的人 | CRWV 信用 | ↓ |
| 12/7 | 賺錢的人 | OpenAI 營收卡在 ~$50B | ↓ |
| 12/13 | 蓋房子的錢 | Nscale 停工、NVDA $118B 擔保 | ↓ |
| **12/18** | **蓋房子的錢** | **CRWV 投資級貸款、NVDA 融資框架第一筆、ORCL 財報優於預期** | **↑** |

**三個答案各自的品質：**

- **CRWV $4.3B（品質最高）：** 三家評等機構給投資級、利率 SOFR+300bp（隱含約 7.4%）、而且**已經完成**。這直接回應上週「Blue Owl 安排不到 CRWV 相關債務」的疑慮。CRWV 週漲 36%。但 Wells Fargo 同週提醒，信用風險已經開始轉化成「專案延遲」——貸款解決的是 CRWV 自己，不是整個 neocloud 群。
- **ORCL（數字好，現金流更差）：** 營收 $22.1B（+38%）、上調 FY27 non-GAAP EPS 到 $8.10+。但**單季 capex $30.8B、比預期多約 50%**；**RPO 從 $664B 降到 $638B，是 2025 年 9 月 OpenAI 合約以來首次季減**（公司說部分合約因美國法規變動移出 RPO）。市場選擇看營收：ORCL 週漲 24%。**上週說這份財報是「OpenAI 營收問題與融資問題第一次交會」——答案是：營收在加速，錢燒得更快，RPO 不再只增不減。**
- **NVDA $500B 框架第一筆（尚未證實）：** 報導指 Goldman、Apollo、Blackstone 在談一筆約 $17B 的貸款，讓客戶買 NVDA 晶片；規模、結構都可能改變，相關各方都沒證實。**這裡有利益衝突（見開頭揭露），所以本報告只描述它在結構上的意義：** NVDA 從 10-Q 的「替客戶的租約擔保」（$118B），進一步走到「替客戶安排第三方貸款」。**不論借款人是誰，NVDA 的營收越來越依賴它自己搭起來的融資管道**——這是上週提出的「產業位置」新風險，本週沒有減輕。

**反方證據（偏多）：** JBL 是**實體製造端**的數字——FY27 營收指引 $50.4B、AI 營收 $27.6B、7 家智慧基礎設施客戶各自超過 $1B。這種訂單看得見、出貨量算得出來的資料，比 RPO 硬。

### 2.2 NVDA：四道檢查繼續暫停

| 條件 | 狀態 |
|---|---|
| 10-Q 實際提交 | ✅ 12/9 |
| 內控缺失補救計畫 | ❌ 本週仍無 |
| $118B 擔保中 neocloud 部分的信用 | 🟡 CRWV 拿到投資級貸款（正面）；Nscale 仍待 Q1 |

股價 141.22（週 +10.7%）、量化 47% → 42%。週一還在 52 週新低，週四單日 +11.8%，**催化劑是一則跟本報告有利益衝突的未證實報導，加上一份沒有美方確認的北京紀要**——兩個都不是四道檢查能用的證據。**維持暫停。** IV/HV 0.38、HV%ile 100：實際波動是一年來最高，權利金相對便宜。

### 2.3 記憶體：需求頂峰 vs 供給反應

| 公司 | 本週 | 事件 |
|---|---:|---|
| MU | +6.6%（週五 −6.2%） | FQ1 營收約 $63.6B、EPS $39.93；FQ2 指引營收約 $68B（共識 $67.4B）；**HBM 2027 售罄**，產業 HBM 2027 年約 $200B（三倍） |
| 2408 南亞科 | −4.6%（週五 −9.0%） | **2027 capex 3,028 億（×3.34）** |
| 2344 華邦電 | +0.5%（週五跌停） | |
| WDC | **+20.1%** | 週五 −3.9% |
| 3260 威剛 | **+24.0%** | 模組廠受惠漲價、不受 capex 拖累 |

**判斷：** MU 的需求面沒有任何壞消息——售罄、指引高於共識。賣壓來自兩件事：(1) 預期太高（Wells Fargo 財報前就降評）；(2) **供給端開始反應**——南亞科一年 capex 翻三倍以上，代表 2028 年的產能會大增。**ram 群組的論點是「2026–27 供不應求」，這週沒有被推翻，但「之後」的不確定性被量化了。** 被指派的 MU 現股（成本 820、現價 806.37、−1.7%）繼續持有；**不在記憶體加碼收租**（MU 已有現股，2408 有 ⚠E）。

### 2.4 台股：權值撐盤，材料殺盤

週線 +4.4%，但結構很分裂：**組裝與晶圓代工反彈**（6669 +14.3%、2308 +9.9%、2317 +8.0%、2382 +7.5%、2330 +5.7%），**記憶體與 PCB 材料重挫**（8046 −8.7%、2408 −4.6%）。大摩預期 NVDA 出租用機櫃會**直接委託鴻海、緯創**——上週「只租不賣」造成的客戶不確定，對 ODM 反而可能是訂單更集中、帳期更好的版本（尚待公司確認）。12/18 的 1.02 兆成交額含富時指數調整，不能全部視為主動買盤。

---

## 3. 財報與事件

### 3.1 ORCL（12/14，FQ2 FY27）— 不在覆蓋池

見 2.1。**法說語氣：** 自信（雲端加速、上調 EPS）；**但 capex 遠超預期、FCF 深度為負、RPO 首次下降**。重申全年 capex $90–95B（扣除客戶預付約 $70B）。

### 3.2 MU（12/17，FQ1 FY27）— 被指派部位

見 2.3。**達標紀錄：** 連續數季超越自身指引，屬於保守指引的管理層；本週股價下跌跟執行力無關。

### 3.3 JBL（12/16，FQ1 FY27）— 不在覆蓋池

營收 $12.55B（+51%，預估 $11.0B）、EPS $4.96（預估 $4.05）；**上調 FY27** 到營收 $50.4B、EPS $22.25、FCF > $1.8B。單日 +23%，週 +34%。以新指引計約 12.5–14 倍。**對覆蓋池的意義：** 支持 tw 群組的 ODM（2317、6669、2382）與 aiinfra 的 DELL——實體伺服器出貨端的需求還在加速。

### 3.4 其他

- **ALKS（health）週 +30.2%：** 12/16 公布 alixorexton（orexin 促效劑）在特發性嗜睡症的二期數據，單日 +27%、十年來最好的一天；2027 年進三期。**這是覆蓋池 health 本週唯一的大動作，而且有明確的臨床催化劑。** 11/15 開的 44 SP 本週到期作廢。
- **CEG 週 +21.1%：** 從上週的 225.93 反彈到 273.67，264 put 從深度價內變成價外。**沒有公司層級的新消息**——是 AI 電力族群整體反彈（OKLO +20.7%、BE +21.0%、VST +11.5%）。
- **APP 週五 +9.2%、週 +9.6%：** 連續第二週找不到明確催化劑。
- **中美晶片：** 北京紀要稱川普願意出口更多晶片，美方未證實；12/9 已批准 H200 出口；**1/10 中美貿易休戰到期**；國會有跨黨派參議員要求撤銷 NVDA 對中國與東南亞的出口許可。

---

## 4. 各產業簡評（週漲跌，12/11 → 12/18）

| 群組 | 週漲跌（由低到高） | 一句話 |
|---|---|---|
| bigtech | AAPL −0.3%、MSFT +2.8%、META +3.7%、GOOGL +5.1%、NVDA +10.7%、**AMD +22.0%** | AMD 跟著 NVDA 與「融資鏈有解」反彈最多 |
| ram | 2408 −4.6%、2344 +0.5%、MU +6.6%、**WDC +20.1%**、**3260 +24.0%** | 週五才轉弱（見 2.3） |
| tw | 2303 +3.1%、2330 +5.7%、3711 +7.3%、2382 +7.5%、2317 +8.0%、2308 +9.9%、**6669 +14.3%** | 上週跌最多的 2308 反彈一半 |
| abf | **8046 −8.7%**、3037 +4.8%、3044 +8.7%、SMCI +20.8% | 南電連兩週最弱；週五 PCB 材料殺盤 |
| aiinfra | VRT +11.3%、DELL +17.8%、**ANET +19.3%** | 三檔都收復上週跌幅 |
| saas | PCTY −2.7%、CRM −3.9%、PAYC −0.5%、NOW +5.2%、CRWD +10.3%、PANW +10.8%、SNOW +11.3%、PLTR +13.6%、OKTA +14.5%、NET +21.1%、**DDOG +22.8%** | 上週跌最多的反彈最多；人資軟體（PCTY、PAYC）兩週都不動 |
| optics | AAOI +1.2%、3008 +3.5%、COHR +14.7%、FN +16.4%、**LITE +20.3%** | |
| power | FSLR +3.4%、VST +11.5%、SMR +13.1%、OKLO +20.7%、BE +21.0%、**CEG +21.1%** | 上週 Nscale 打下來的全部收回 |
| leo | RKLB +7.3%、PL +11.6%、LUNR +15.0%、ASTS +17.6% | |
| defense | RTX −2.1%、LMT −1.5%、NOC −1.4%、GD −1.3% | 風險偏好回來，國防唯一下跌的群組 |
| defsemi | MCHP +8.4%、MTSI +19.0% | |
| passives | 3026 −1.1%、2327 +4.7%、6173 +5.2%、2492 +5.9%、2472 +7.0% | 週五材料殺盤 |
| siwafer | 3016 −3.4%、6488 +4.8%、5483 +5.5%、3532 +9.9%、6182 +2.2% | |
| health | LLY −4.4%、ABBV −1.9%、EW +0.1%、LNTH +0.1%、PGNY +2.0%、MDT +2.1%、**ALKS +30.2%** | 跟大盤反向（資金回流科技） |
| fins | MORN −2.8%、OWL +2.8%、HOOD +9.0% | |
| aiapps | UBER −0.9%、APP +9.6% | |

---

## 5. QM 掃描（`analyze.sh qm`，bigcap）

宇宙 8,587 → Stage 1 1,041 → Stage 2 **9 檔突破型態、6 檔 EP**（修正 bug 後；原本 7 檔 EP，見第 7 節）。完整報告見同日的 QM Scan。

**🔴 本週新觸發（4 檔）：** FENC（+16.3%）、GPGI、PRG、RHLD。上週觸發的 RYTM、PUBM 繼續走高；PEPG 回到區間高點下方（−2.2%）。
**❌ 踢出（8 檔）：** TFX、VVV、VIK、SKY、CLX、BILL 跌破 20DMA；HTHT 觸發後跌破；XHG EP 回補。**大盤反彈週踢出 8 檔，上週殺盤週踢出 21 檔。**

**觀察名單依產業（35 檔，≥ 25 門檻）：**

| 產業 | 檔數 | 名單 |
|---|---:|---|
| Industrials | 10 | ATI、EXPO、GPGI、GVA、PRG、RHLD、WWD；航空 EP：LTM、RYAAY、VLRS |
| Technology | 8 | 應用軟體：DOCU（EP）、PD（EP）、PUBM、WLTH（EP）、YMM；IBEX；**台股工業電腦 EP：6166 凌華、8234 新漢** |
| Healthcare | 7 | ATRC（EP）、**BBIO（新）**、**EW**、FENC、PEPG、RYTM、VCEL |
| Consumer Cyclical | 5 | CVNA、DRI（EP）、LIND、SFIX（EP）、TKLF（EP） |
| 其他 | 5 | ATHM、DIS、PRCH、2548.TW（EP）、GTE（EP） |

**解讀：**

- **沒有任何產業超過 29%**（Industrials 10/35）。Industrials 仍是三個不相關的故事：航空（三檔 EP 都守住跳空，雖然 Brent 本週回升 4%）、金屬加工（ATI、GPGI）、工程服務（EXPO、GVA、RHLD）。**不是主題。**
- **應用軟體連續第二週出現：6 → 5 檔**（BILL 破線出局，其餘 DOCU、PD、PUBM、WLTH、YMM 都還在，PUBM 觸發後 +11.9%）。兩週都在，但**規模仍是 5/35，四道沒跑，不構成覆蓋池理由**。下週若 DOCU、PD 的 EP 撐滿 10 天（目前 9 天），可以考慮跑四道。
- **台股回到觀察名單**：6166 凌華、8234 新漢（工業電腦／邊緣 AI）、2548 華固（營建）。**本週第一次有台股 EP**，但三檔都是 0 天，下週看。
- **觀察名單仍然沒有 AI 硬體**——第六週。SOX 週漲 11% 是從深跌反彈，不是整理後突破，QM 抓不到是正確的。

**評分最高：** WWD 51% BUY（航太零件，距觸發 −2.5%）、GVA 48% BUY（工程營建）、6166.TW 44% BUY（EP）。

**跟覆蓋池的交叉：** 只有 **EW**（距觸發 −1.9%，已追蹤 14 天，**再 1 個交易日未觸發就 stale**）。量化 32% HOLD、IV/HV 1.15。

---

## 6. 量化排序（`analyze.sh all`，0 錯誤）

| 代號 | 訊號 | 分數 | 上週 | 備註 |
|---|---|---:|---:|---|
| **DELL** | BUY | **58%** | 53% | 週 +17.8%；Nscale 的 $2.54B 租約仍未解決 |
| **WDC** | BUY | **58%** | 46% | 320 CC 12/24 到期，幾乎確定被叫走 |
| **CRM** | BUY | 57% | 50% | 被指派部位（成本 240、現價 157.66） |
| 3037 | BUY | 57% | 52% | 本週理論上被指派（638） |
| 3711 55%、6669 54%、3044 54% | BUY | | | |
| **LLY** | BUY | **52%** | 38% | 週跌 4.4% 但分數大升 |
| MORN 50%、FSLR 50% | BUY | | | |
| COHR、DDOG、PL 49%；PCTY、BE、3260 48% | BUY | | | |
| **CEG** | BUY | 47% | 54% | 股價漲 21%，分數反而降（動能／估值面） |
| **RTX** | BUY | 47% | — | 上週 HOLD；本週 💰 |
| NVDA 42%、AMD 40%、MU 40% | BUY | | | |
| **ANET** | **HOLD** | 31% | 42% | 週漲 19% 後降為 HOLD → 只能 CC |
| MSFT 30%、MDT 32%、EW 32% | HOLD | | | 三檔都從 BUY 掉到 HOLD |

**墊底：** UBER 0%、3008 0%、META 1%、2472 1%、GOOGL 2%、6488 2%、2308 2%、HOOD 4%、SNOW 5%。

**分數的方向跟股價常常相反：** CEG 漲 21%、分數從 54% 降到 47%；ANET 漲 19%、從 BUY 掉到 HOLD；LLY 跌 4.4%、分數從 38% 升到 52%。這是模型裡動能（RSI 過熱）與分析師目標價空間的機械效果，**不是基本面變化**——兩週內沒有任何一檔有財報。

---

## 💵 選擇權收租候選

> 篩選邏輯：量化分數 × 年化權利金殖利率（30Δ，約 30 天到期）。
> 只列「看好、且波動大到權利金值得收」的名字。非投資建議。
> 美股全部 `SRC = IV`（無 `HV*`）；台股是 HV20 理論值。

### 先檢討：12/18 到期批

| 代號 | 履約價 | 12/18 收 | 緩衝 | 結果 | 上週 |
|---|---:|---:|---:|---|---:|
| **CEG** | 264 | 273.67 | +3.7% | ✅ **作廢，收全額權利金** | −14.4% |
| **DDOG** | 170 | 203.12 | +19.5% | ✅ 作廢 | −2.7% |
| **BE** | 173 | 212.87 | +23.0% | ✅ 作廢 | +1.7% |
| COHR | 198 | 293.34 | +48.1% | ✅ 作廢 | +29.2% |
| ALKS | 44 | 69.58 | +58.1% | ✅ 作廢 | +21.5% |
| PCTY | 164.5 | 175.16 | +6.5% | ✅ 作廢 | +9.5% |
| LLY | 1,290 | 1,315.00 | +1.9% | ✅ 作廢（緩衝一週從 6.6% 縮到 1.9%） | +6.6% |
| **3037.TW** | 638 | 633 | −0.8% | 🔴 **指派**（理論值） | −5.3% |

**上週對 CEG 的判斷是「接受指派、這就是願意長抱的名字」——結果一週內反彈 21%，沒有被指派。** 這不是判斷對了，是運氣：如果 12/18 剛好收在 260，結論一樣是「願意持有」。**要從這批學到的是：「被指派也願意長抱」這條規則讓上週不需要在最低點恐慌滾倉**；DDOG 也一樣（上週建議接受指派、不滾倉，本週 +22.8%）。

**其餘部位：**

| 部位 | 到期 | 現價 | 緩衝／狀態 |
|---|---|---:|---|
| WDC 320 CC | 12/24 | 365.10 | 🔴 價內 14%，**幾乎確定被叫走**——成本 320、以 320 賣出，獲利 = 兩次權利金 |
| CRWD 200 SP | 12/31 | 255.14 | +27.6% ✅ |
| MSFT 430 SP | 2027/1 | 452.15 | +5.1%（上週 +2.3%） |
| MDT 90 SP | 2027/1 | 93.21 | +3.6%（上週 +1.4%） |

**已被指派的股票：**

| 代號 | 成本 | 12/18 收 | 未實現 | 上週 |
|---|---:|---:|---:|---:|
| WDC | 320 | 365.10 | **+14.1%**（12/24 以 320 被叫走） | −5.0% |
| MU | 820 | 806.37 | −1.7% | −7.7% |
| CRM | 240 | 157.66 | **−34.3%** | −31.4% |
| SNOW | 310 | 294.88 | −4.9% | −14.5% |
| PL | 12 | 13.23 | **+10.3%** | −1.3% |
| 3026.TW | 690 | 349 | −49.4%（理論值） | −48.8% |
| **3037.TW（新）** | 638 | 633 | −0.8%（理論值） | — |

**🅰 曝險：** SP 形式的 🅰 從 5 筆降到 **1 筆（MSFT）**；🅰 現股：MU、3026、3037（WDC 12/24 出場）。**🆂：** CRWD SP 一筆，現股 CRM、SNOW 兩筆仍在虧損。**這是兩個月來 🅰 SP 最少的一週，有空間加一筆。**

### 本週候選

**相關性標註：** 🅰 AI（含 AI 電力） ｜ 🆂 SaaS ｜ 🅷 醫療 ｜ 🅳 國防

| 代號 | 策略 | 量化分數 | IV | 30Δ 履約價 | 年化殖利率 | 相關 | 備註 |
|---|---|---:|---:|---:|---:|---|---|
| **RTX** | **Sell Put** | 47% | 26% | 195 | 19% | 🅳 | **💰 IV/HV 1.22**、HV%ile 17。**跟 AI 融資鏈零相關**，本週是唯一下跌的群組（−2.1%，資金從防禦股流出）——在別人追科技時收防禦股的貴權利金。財報 1/26，**選 1/15 或 1/22 到期**（都在財報前） |
| **LLY** | **Sell Put（續做）** | 52% | 29% | 1,260 | 21% | 🅷 | **💰 IV/HV 1.27**、HV%ile 10。1,290 剛作廢；量化從 38% 升到 52%。續做 1,260（−4.2%）。財報 2/3，1 月到期沒問題 |
| **PCTY** | **Sell Put（續做）** | 48% | 31% | 168.5 | 23% | 🆂 | IV/HV 1.12（接近 💰）、HV%ile 15。164.5 剛作廢。saas 群組兩週來表現最穩定的名字，跟 AI 無關。財報 2/4 |
| **PL** | **Covered Call（已持有現股）** | 49% | 71% | 1/15 到期 15 call | ~40% | — | 成本 12、現價 13.23。15 call 中間價約 $0.43（+13% 價外），**被叫走也在成本之上 25%**。週五 +7.6% 後賣 call，權利金比較厚 |
| CEG | Sell Put（**條件式**） | 47% | 41% | 260 | 30% | 🅰 | 264 put 剛作廢；**上週已經決定「被指派也願意持有」**，論點（Calpine 帶來已入帳的營收成長、核能基載）沒有變。IV/HV 0.67（不是 💰）。**條件：週一開盤不要追在週漲 21% 之後**——等回測 265 附近再開，或選 255。財報 2/24 |

**刻意不列（INCOME 高）：**

- **台股全部（3037、3044、6669、3711、2492、6173、3026、3260、2327、2408）：** HV%ile 73–95，理論殖利率是兩週劇烈波動灌出來的；3037 剛被指派；週五 PCB 材料、記憶體大跌。**台股收租繼續暫停（第三週）。**
- **LUNR（41.3）、AAOI（37.8）、OKLO（24.4）：** 毛利率為負或尚無營收。
- **DELL（32.8，量化 58% 第一）：** 延後條件是「Nscale 的 Q1 融資有結果」——**本週沒有結果**。CRWV 拿到貸款是正面訊號，但 DELL 的曝險具體在 Nscale（$2.54B 租約），不是 CRWV。**第三週延後**；IV/HV 0.53，權利金相對實際波動很便宜，延後的成本不高。
- **COHR（30.3）、BE（29.3）、SMCI、LITE、VRT、AMD、MTSI：** 🅰 同因子，本週只開 CEG 一筆。COHR 剛作廢、+14.7%，排第二順位；BE 週漲 21%，但上週論點受挫的部分（Nscale）還沒解決。
- **WDC（29.5）、MU（18.8）、PL：** 已持有現股（PL 改做 CC，見上）。
- **OKTA（25.1）、DDOG（22.7）、NET、CRWD：** 🆂 已有 CRWD SP + 兩檔虧損現股 + 本週 PCTY。DDOG 週漲 23%、IV/HV 0.71——**剛賺完一輪，不在大漲後立刻追**。
- **NVDA（20.4）：** 四道暫停；IV/HV 0.38。
- **APP（20.0）：** 連兩週原因不明的大漲。
- **FSLR（17.6）：** 政策驅動的復甦賭注，第三週不列。
- **ANET：** 本週降為 HOLD → 規則上只能 CC，手上沒有現股。上週設的兩個條件（ORCL 沒引發第二輪殺盤、🅰 SP ≤ 2 筆）**其實都達成了，但訊號先掉了**——錯過的是週漲 19% 的那一段。

**本週重點：** 12/18 到期批 8 筆裡 7 筆作廢、1 筆理論指派，**上週「接受指派、不滾倉」的決定讓 CEG、DDOG 都免於在低點認賠**。本週優先開**跟 AI 無關的 💰 名字**（RTX、LLY）——科技反彈、資金從防禦股流出，正是防禦股權利金偏貴的時候。🅰 只加一筆條件式的 CEG。

**本週不建議收租：** MORN（26%、IV/HV 1.06，但規模小）、PAYC（26%）、NOC（20%）、AAPL（18%）、GD（14%）、MDT（16%，已有 90 SP）、MSFT（24%，已有 430 SP）——**是因為權利金薄或已經有部位，不是因為不看好**。

---

## 7. 工具修正

### `detect_ep`：當天就回補的跳空不再算 EP

**問題：** 6213.TW（聯茂，CCL 銅箔基板）12/18 開盤 550（前收 517、跳空 +6.4%），在 19 倍均量下一路殺到收盤 471（−8.9%）——**當天就把跳空完全回補，還跌破前收**。掃描器仍把它列為 EP、以 `holding` 狀態加進觀察名單。

**根本原因：** `stage2_patterns.detect_ep` 只用**開盤價**算跳空，從不檢查收盤是否守住前收。之前的修正有把 `last_close` 存進去（修正了顯示），但沒有擋下這種情況；而 `watchlist.step_ep` 的回補判斷只會在**下一次**掃描才跑。結果就是「開高走低的失敗跳空」在觀察名單上活過第一天。

**修正（`scripts/qm/stage2_patterns.py`）：** 收盤 < 前收的跳空直接不算 EP——跟 `step_ep` 判定 `filled` 是同一條規則，只是在第一天就套用。新增 `scripts/qm/test_stage2.py`（不連網，合成 K 棒：守住的跳空 → EP；當天回補 → 不是 EP）；`test_watchlist.py` 仍全數通過。從 Stage 2 重跑後 EP 從 7 檔變 6 檔，6213 已從觀察名單移除。其他 6 檔 EP 收盤都守在前收之上。

**附帶觀察：** 6213 是週五 PCB 材料殺盤的其中一檔——掃描器差點把當天最弱的族群標成「跳空突破」。

---

## 8. 覆蓋池調整

### ➕ 新增

無。觀察名單最大產業 29%（Industrials，非單一主題）；應用軟體 5 檔第二週，記下但沒跑四道。

### ⏸ 維持

- **NVDA：四道暫停（第五週）。** 本週的大漲有利益衝突的催化劑，不能當成證據；補救計畫仍無。
- **DELL：** 量化 58% 第一。角色維持「neocloud 信用的晴雨表」；Nscale Q1 融資是觀察點。
- **ram：** 不因南亞科 capex 調整——2026–27 供不應求的論點沒變，但**2028 年的供給反應已經出現**，下次調整 ram 群組時要把「capex 週期」放進四道的第一道（產業位置）。
- **health：** ALKS 的二期數據是覆蓋池自己的催化劑（不是 QM 訊號），論點加強。EW 下週大概率 stale，按規則不影響覆蓋池。

### ➖ 移除

無。

---

## 9. 下週觀察清單（聖誕假期週，12/25 休市）

| 日期 | 事件 | 看什麼 |
|---|---|---|
| 12/21（一） | ANT 納入 Nasdaq-100 | 被動資金買盤（估計 $6B–$18.7B，說法不一）；**利益揭露，本報告不做判斷** |
| 12/23（三） | PCE、GDP（依單一來源，待確認） | 核心通膨是否延續 9 月以來的上升 |
| 12/24（四） | **WDC 320 CC 到期**、美股半日 | 被叫走，WDC 部位結束 |
| 12/25（五） | 美股休市 | |
| 12/31 | CRWD 200 SP 到期 | 價外 28% |
| 持續 | Nscale Q1 融資、NVDA $17B 貸款是否證實 | |
| 持續 | NVDA「只租不賣」：鴻海、緯創是否確認承接出租機櫃 | |
| **2027/1/10** | **中美貿易休戰到期** | 晶片出口是否寫進協議；國會撤銷許可的壓力 |
| 2027/1 中 | MSFT 430、MDT 90、本週新開的 RTX／LLY／PCTY／PL 到期 | |
| 2027/1/26 | RTX 財報 | 新開 SP 的到期日必須在這之前 |

---

## ⚠️ 限制

- **利益衝突：** Anthropic 相關事件（NDX 納入、$17B 貸款報導）與本報告撰寫者有關，只作事件描述；NVDA 的判斷刻意不採用這則報導。
- ANT 週五收盤：報導寫 $147.78（+7.5%），yfinance 是 $155.07——差異未查證，本報告不採用任何一個數字做判斷。
- NVDA $17B 貸款報導未經任何一方證實；北京對中美晶片會談的紀要沒有美方確認。
- MU 的 FQ2 指引數字來自二手分析（$68B），各來源有出入。
- ORCL 週五後的股價反應各來源說法不一；本報告用 yfinance 收盤（97.18 → 120.46）。
- 12/23 PCE／GDP 日期只有單一來源。
- 台股部位與殖利率都是 HV 理論值；3037 的「指派」為理論部位。
- 量化分數看不到客戶信用、擔保、政策、產能週期風險。

---

## 資料來源

**宏觀與市場**
- [How major US stock indexes fared Friday 12/18/2026 (AP via The Telegraph)](https://www.thetelegraph.com/business/article/how-major-us-stock-indexes-fared-friday-12-18-2026-22588292.php)
- [Stocks close higher a third day: S&P 500 gains 3.3% on the week (The Company Chronicle)](https://thecompanychronicle.com/story/stocks-close-nasdaq-up-1-9-percent-sp500-3-3-percent-week-micron-falls-6-2-percent-december-18-2026)
- [Nasdaq gains 1.9% for a 5.5% week (MLQ)](https://mlq.ai/news/nasdaq-gains-19-for-a-55-week-as-anthropic-jumps-13-before-index-entry/)
- [S&P 500 soars 3.2%, Dow jumps more than 1,000 points (AP via Bozeman Daily Chronicle)](https://www.bozemandailychronicle.com/wire/business/s-p-500-soars-3-2-and-the-dow-jumps-more-than-1-000-points/article_13439cff-0d2d-5086-a712-5db51f20b4d2.html)
- [S&P 500 soars over 3%, Nasdaq jumps more than 4% on resurgent AI trade (Investing.com)](https://investing.com/news/stock-market-news/us-stock-futures-upbeat-after-tech-rebound-boosts-wall-st-5091347)
- [Nvidia Jumps 10%, Chip Stocks Lift S&P 500 (Benzinga)](https://www.benzinga.com/markets/equities/26/12/64265499/stock-market-today-nvidia-trump-china-chips-sp500-best-day)
- [Market Review: December 18, 2026 (Investrade)](https://investrade.com/market-review-december-18-2026/)
- [Week of Dec 21, 2026 calendar (Thrive in Markets)](https://thriveinmarkets.com/calendar/2026-12-21/)

**融資鏈 / NVDA / Anthropic**
- [CoreWeave Stock Extends Rally After $4.3 Billion Investment-Grade Loan (IBTimes)](https://ibtimes.com.au/coreweave-shares-rise-4-3-billion-loan-1880816)
- [CoreWeave Sinks 7% as Wells Fargo Warns Neocloud Credit Risk Is Causing "Project Delays" (TIKR)](https://www.tikr.com/blog/coreweave-sinks-7-as-wells-fargo-warns-neocloud-credit-risk-is-causing-project-delays)
- [Texas Data Center Audit and Nscale Construction Pause (CTOL)](https://www.ctol.digital/news/texas-data-center-audit-nscale-coreweave-financing-risk/)
- [Anthropic in talks to borrow $17B to buy Nvidia chips, Bloomberg says (TNW)](https://thenextweb.com/news/anthropic-17b-debt-nvidia-chips-goldman-apollo-blackstone)
- [Anthropic Reportedly Seeks First $17B Slice Of Nvidia's $500B Financing Framework (Stocktwits)](https://stocktwits.com/news-articles/markets/equity/anthropic-reportedly-seeks-first-17-b-slice-of-nvidia-s-500-b-financing-framework/cNdGivfRaTt)
- [Nvidia Stock Rises 11.8% on Reports of Anthropic Deal (Gotrade)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-18-2026/)
- [Nvidia Stock Falls 3.1%, Hits 52-Week Low (Gotrade)](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-december-15-2026/)
- [Stock Market Today, Dec. 16: Nvidia Rises After Beijing Readout (Motley Fool)](https://www.fool.com/coverage/stock-market-today/2026/12/16/stock-market-today-dec-16-nvidia-rises-after-beijing-readout-on-expanded-chip-exports/)
- [China says Trump and Xi agreed to cooperate on chips, but the details are missing (investingLive)](https://investinglive.com/stock-market-update/china-says-trump-and-xi-agreed-to-cooperate-on-chips-but-the-details-are-missing/)
- [Trump-Xi Summit, China Says US Willing to Export More Chips (Gotrade)](https://www.heygotrade.com/en/news/trump-xi-summit-us-chip-exports-china/)
- [Anthropic is set to join the Nasdaq-100 (CNBC)](https://www.cnbc.com/2026/12/18/anthropic-is-set-to-join-the-nasdaq-100-the-shares-should-be-in-demand-next-week.html)
- [Anthropic Shares Rise as Nasdaq-100 Inclusion Is Scheduled for December 21 (Yahoo Finance)](https://finance.yahoo.com/markets/stocks/articles/anthropic-shares-rise-nasdaq-100-110022330.html)

**財報**
- [Earnings call transcript: Oracle tops Q2 2027 estimates (Investing.com)](https://za.investing.com/news/stock-market-news/earnings-call-transcript-oracle-tops-q2-2027-estimates-as-cloud-growth-accelerates-93CH-4628060)
- [Oracle Fades Initial Spike As Backlog Unexpectedly Shrinks, CapEx Explodes To Record $31 Billion (ZeroHedge)](https://www.zerohedge.com/markets/oracle-fades-initial-spike-backlog-unexpectedly-shrinks-capex-explodes-record-31-billion)
- [Oracle (ORCL) Stock Jumps As Q2 Results Clash With CapEx Risk (Yahoo Finance)](https://finance.yahoo.com/markets/stocks/articles/oracle-orcl-stock-jumps-q2-231610580.html)
- [Micron Q1 FY27 press release (SEC 8-K)](https://www.sec.gov/Archives/edgar/data/0000723125/000072312526000042/a2027q1ex991-pressrelease.htm)
- [Micron stock falls after hours despite Q1 earnings beat (CNBC)](https://www.cnbc.com/investingclub/2026/12/17/micron-earnings-q1-2027-stock-reaction.html)
- [Micron stock slumps as Wall Street says some guidance was 'underwhelming' (Yahoo Finance)](https://finance.yahoo.com/markets/stocks/article/micron-stock-slumps-as-wall-street-says-some-guidance-was-underwhelming-171536827.html)
- [Jabil Posts First Quarter Results, Raises Fiscal 2027 Outlook (Business Wire)](https://www.financialcontent.com/article/bizwire-2026-12-16-jabil-posts-first-quarter-results)
- [Why Jabil Rocketed Over 20% Today (Motley Fool)](https://www.fool.com/investing/2026/12/16/why-jabil-rocketed-over-20-today/)
- [ALKS Stock Clocks Best Day In Over 10 Years (Stocktwits)](https://stocktwits.com/news-articles/markets/equity/alks-stock-clocks-best-day-in-over-10-years-after-outstanding-mid-stage-sleep-disorder-trial-data/cNdGVO6RacR)
- [Alkermes Hits 52-Week High As Alixorexton Aces Mid-Stage Trial (IBTimes)](https://ibtimes.com.au/alkermes-shares-alixorexton-sleep-disorder-trial-1880668)
- [Constellation Energy is more than an AI power play (CNBC)](https://cnbc.com/2026/12/18/constellation-energy-is-more-than-an-ai-power-play-why-im-buying-the-stock.html)
- [The Dip Is Here: 2 AI Power Stocks Down More Than 45% (Motley Fool)](https://www.fool.com/investing/2026/12/10/dip-here-ai-power-stocks-down-that-id-buy-before-2027-vertiv-bloom-energy/)
- [Datadog shares jump 8.1% to a session high (Unusual Whales)](https://unusualwhales.com/news/datadog-ddog-stock-jumps-session-high-2026-12-17)

**台股**
- [台股本週上漲1622點 上市公司總市值回升至126兆元（中央社）](https://www.cna.com.tw/news/afe/202612180276.aspx)
- [台股39000點得而復失 週線上漲1622點（中央社）](https://www.cna.com.tw/news/afe/202612180162.aspx)
- [【12/18 台股收盤】漲逾千點後回吐 85%，記憶體與 PCB 材料重挫](https://www.pocket.tw/school/articles/article-mxsnqvlx/)
- [外資買超台股逾207億 敲進金融股、調節台塑聯電](https://tw.news.yahoo.com/%E5%A4%96%E8%B3%87%E8%B2%B7%E8%B6%85%E5%8F%B0%E8%82%A1%E9%80%BE207%E5%84%84-%E6%95%B2%E9%80%B2%E9%87%91%E8%9E%8D%E8%82%A1-%E8%AA%BF%E7%AF%80%E5%8F%B0%E5%A1%91%E8%81%AF%E9%9B%BB-103014418.html)
- [美光財報報喜股價卻重挫！華邦電殺至跌停、南亞科大跌近9%（風傳媒）](https://www.storm.mg/article/11192301)
- [白天股價被修理、晚上丟震撼彈！這大廠支出暴增3.34倍](https://tw.news.yahoo.com/%E7%99%BD%E5%A4%A9%E8%82%A1%E5%83%B9%E8%A2%AB%E4%BF%AE%E7%90%86-%E6%99%9A%E4%B8%8A%E4%B8%9F%E9%9C%87%E6%92%BC%E5%BD%88-%E9%80%99%E5%A4%A7%E5%BB%A0%E6%94%AF%E5%87%BA%E6%9A%B4%E5%A2%9E3-34%E5%80%8D-%E5%B0%88%E5%AE%B6%E7%A4%BA%E8%AD%A61%E9%9A%B1%E6%86%82-120100399.html)
- [PCB族群血流成河！南電、景碩殺逾6%](https://tw.news.yahoo.com/pcb%E6%97%8F%E7%BE%A4%E8%A1%80%E6%B5%81%E6%88%90%E6%B2%B3-%E5%8D%97%E9%9B%BB-%E6%99%AF%E7%A2%A9%E6%AE%BA%E9%80%BE6-%E9%80%993%E6%AA%94%E5%B0%8F%E5%85%B5-%E6%89%9B%E5%A4%A7%E6%97%97%E7%AA%81%E5%9C%8D-035100876.html)
- [12/18台股衝39,409只剩170點：外資買207億（金秘書財經整理）](https://vocus.cc/article/6b24e6d3fd8978000140f2b9)
- [12/13 產業五件事：輝達從賣設備改成租設備](https://vocus.cc/article/6b1e5ed8fd897800019981a3)
