# 週報 2026-12-07 — 帳的問題變成正式文件：NVDA 延遲 10-Q、OpenAI 營收卡關；收租 11/07 批全數價外到期，醫療群聚連四次居首，EW 加入覆蓋池

> 資料截至：美股 **12/4（五）收盤**、台股 **12/7（一）收盤**（台股已反映美股週五的大跌）。選擇權資料抓取於 12/7 上午（台灣時間），美股報價為週五收盤。
> 非投資建議。
> **利益揭露：** 本報告由 Anthropic 的 Claude 協助撰寫。文中提到 Anthropic（ANT）只作為市場事件描述，不對 ANT 做任何投資判斷。

---

## 0. 三個結論

1. **上週說「帳還在」，這週帳變成了正式文件。** NVDA 12/4 提交 12b-25（延遲 10-Q），揭露**財報內部控制存在重大缺失（material weaknesses）**、正在**重新檢查部分輸往台灣的管制產品出貨**是否符合美國出口規定，董事會調查範圍涵蓋 Huang 本人。公司說目前沒有造成歷史財報重編。同一天 WSJ 報導 **OpenAI 年化營收卡在約 $50B、比內部 Q4 目標低近 20%**。SOX 週五 −6.4%，NVDA 週跌 7.8%；台股 12/7 跌到 39,327（−4.0%），盤中一度 −5%。**四道檢查暫停的判斷不變，而且現在有更具體的理由：管理層自己承認了內控缺失。**
2. **這週的 AI 賣壓換了方向：從「誰在花錢」變成「錢會不會回來」。** 上上週是 NVDA 的人、上週是 CRWV 的信用、這週是 **OpenAI 的營收**——AI 資本支出鏈的最上游收入端。MSFT 週跌 8.7%，2020 年 3 月以來最差的一週，比 NVDA 還多。但大盤持平（S&P −0.01%），醫療、國防、資安、記憶體都漲：**市場在 AI 內部重新分配，不是全面撤出。**
3. **收租：11/07 批 8 筆全部價外到期，未平倉 SP 從 16 筆降到 9 筆、價內只剩 CEG 一筆。** 🅰 曝險從 10 筆降到 4 筆，上週「不新增 🅰」的前提（10 筆）已經不存在。本週首選 **MSFT 430 Sell Put（💰 IV/HV 1.36）** 與 **MDT 90 Sell Put（🅷，剛通過四道）**。QM 觀察名單 35 檔、醫療 17 檔（49%），連續第四次在門檻以上居首；**EW 跑完四道，加入 health**；REGN 型態已觸發，但 PTAB 專利裁決（2027 年 3 月初）是二元事件，**延後**。

---

## 1. 宏觀

| 指標 | 12/4 收 | 週變化 | 解讀 |
|---|---:|---:|---|
| S&P 500 | 7,297.07 | **−0.01%** | 週四 7,406 → 週五 −1.47% |
| Nasdaq | 24,186.78 | +0.2% | 週五 −2.37% |
| SOX | 9,362.48 | +1.9% | 週四收復 10,000（+3.9%），週五 **−6.4%** |
| VIX | 21.67 | 23.81 → 21.67 | 週四低到 18.46 |
| 10Y | 5.02% | +8bp | 週二、三碰到 5.08% |
| 11 月非農 | **−6,000** | 預期 +90k | 前兩月下修 78k；失業率 4.0%（勞動參與下降） |
| 12/9 FOMC | 升 25bp 機率 95–100% | — | 疲弱就業只打消了升 50bp 的討論；12/10 公布 CPI |
| 加權指數 | 12/4 40,963；**12/7 39,327** | 週 +4.21%；12/7 **−4.0%** | 選後兩天大漲 → 12/4 −1,080 → 12/7 再 −1,637 |

**一週時間線：**

| 日期 | 事件 |
|---|---|
| 11/28（六） | 九合一：國民黨 11 席、民進黨 10 席、無黨籍 1 席；**核電公投（第 22 案「廢除非核家園」）通過**：同意 743 萬票（61.99%），超過 500 萬門檻 |
| 11/30（一） | 台股選後首日 +1,811 點，收 41,119 |
| 11/30–12/1 | **BE 兩天各漲約 18%**——報導指 SpaceX 擬在 Starbase 的 $24B AI 資料中心部署約 4.3GW Bloom 燃料電池（屬報導，非公司公告） |
| 12/2（三） | NSA 呼籲加速遷移到抗量子加密；**CRM、SNOW 財報**（見第 3 節） |
| 12/3（四） | 資安股 NET、PANW、CRWD 單日 +9–15%；**Huang 在參議院銀行委員會作證**三小時（出口管制）；SOX 收復 10,000 |
| 12/4（五） | **NVDA 12b-25**（重大內控缺失、台灣出貨重查）；**WSJ：OpenAI 營收低於目標近 20%**；非農 −6k；SOX −6.4%；外資賣超台股 412 億 |
| 12/7（一） | 台股 −4.0%、失守 4 萬點與年線；3037、3026 跌停，被動元件、矽晶圓普遍 −5% 到 −10% |

---

## 2. 本週主題

### 2.1 NVDA：從「調查中」到「已承認」

| 項目 | 11/28 狀態 | 12/7 狀態 |
|---|---|---|
| CEO | Huang 復任 | 12/3 參議院作證，承認有含 NVDA 晶片的電腦被走私到中國，否認「明知故犯」；措辭從眾院的「to the best of my knowledge」改成「did not believe」 |
| 內控 | S&P 負向觀察理由之一 | **12b-25 正式揭露重大內控缺失**；FY2026 年報的內控結論不應再被依賴 |
| 出貨 | — | **重新檢查輸往台灣的管制產品出貨**；客戶未具名 |
| 財報 | — | 延遲 10-Q；公司稱沒有造成歷史財報重編 |
| 股價 | 150.49 | **138.81**（−7.8%） |

**判斷：** 四道檢查的第四道（管理層可信度）現在有了負面的正式證據。量化表上 NVDA 48% BUY、Fwd P/E 8.4x——**8.4x 的分母仍然是被調查的對象**，依然不能當資料點。**台灣出貨重查是台股的直接風險**：如果被查到的出貨經過台灣的伺服器／ODM 供應鏈，影響的不只是 NVDA。目前沒有任何台灣公司被點名。觸發重新評估的條件更新為：**10-Q 實際提交 + 內控缺失的補救計畫**。

### 2.2 OpenAI 營收：AI 資本支出鏈的收入端第一次出現裂縫

WSJ 報導：OpenAI 年化營收在 11 月卡在約 $50B，兩個月持平，比內部 Q4 目標低近 20%（另有報導指 ChatGPT 活躍用戶也低於目標）。注意：年化營收是估計值，不是已入帳的營收；OpenAI 未回應。

**為什麼這比前兩週的事件重要：** 前兩週的問題是「花錢的人（NVDA 治理）」和「借錢的人（CRWV 信用）」，這週是「**賺錢的人**」。整條鏈是 OpenAI 營收 → 算力合約 → neocloud（CRWV 的 OpenAI 合約約 $22B）→ 伺服器（DELL）→ GPU（NVDA）→ 台灣供應鏈。最直接的受害者：

- **MSFT −8.7%**（持有約四分之一 OpenAI），2020 年 3 月以來最差的一週；
- neocloud：CRWV 週五 −12%（54.62 → 47.94）；
- **ORCL 週五 −9.4%**（107.69 → 97.52），本週（日期未確認，12/9–14 之間）財報。

**跟覆蓋池的關係：** DELL 上週的結論是「風險在客戶的資產負債表」，這週那個風險往前走了一步。DELL 本週仍是量化 51% BUY、週漲 12.1%（週五前），但 OpenAI 報導出來那天 DELL 跟著跌。

### 2.3 AI 內部的重新分配：誰漲了

大盤持平之下，覆蓋池分化非常大（見第 4 節）：

| 漲 | 原因 |
|---|---|
| 資安 NET +29%、PANW +27%、CRWD +23% | NSA 抗量子加密警告；Bernstein 提醒遷移早就在進行，**目前是預期，不是訂單** |
| BE +32% | SpaceX 4.3GW 報導（未經公司確認） |
| 記憶體 MU +12%、2408 +16%、2344 +14% | 合約價 Q4 續漲 13–18%（TrendForce）；Goldman 升評 MU；MU 12/17 財報 |
| 醫療、國防 | 防禦性，跟 AI 不同步 |

| 跌 | 原因 |
|---|---|
| MSFT −8.7%、NVDA −7.8% | OpenAI、內控 |
| CRM −9.1%、NOW −9.0% | CRM cRPO 指引減速（見 3.1）；「AI 吃掉 SaaS」的老論點 |

---

## 3. 財報與事件

### 3.1 CRM（12/2，FQ3 FY27）— 數字很好，Q4 cRPO 指引讓股價 −10%

| 項目 | 數字 |
|---|---|
| 營收 | $11.63B（共識 $11.47B） |
| Non-GAAP EPS | **$4.14**（共識 $3.45，含投資收益） |
| FY27 營收指引 | 中值上修 $75M，至 $46.25–46.40B |
| FY27 EPS 指引 | 上修至 $17.31–17.33 |
| Q4 營收指引 | $12.14–12.29B（+8–10%） |
| **Q4 cRPO 成長指引** | **~9%**（StreetAccount 預期 ~11%；Q3 為 15%） |

**法說語氣：** 創紀錄、AI 數字亮眼，但 cRPO（未來 12 個月合約營收）是下一季營收的領先指標，減速是市場最在意的。**管理層紀錄：** 連續 beat、小幅上修，偏保守。量化分數 62% BUY（覆蓋池第一，主要來自 EPS +20% surprise 與 Fwd P/E 11.2x）——**但 EPS surprise 有一部分是投資收益，不是本業**。

**對被指派部位（成本 240，現價 180.23，−24.9%）的意義：** 本業沒有壞，但「SaaS 被 AI 取代」的論點在 cRPO 減速之後會更有聲量。不加碼、不在成本以下賣 CC。

### 3.2 SNOW（12/2，FQ3 FY27）— 連續第四季加速

產品營收 $1.68B（**+45%**，前一年同期 +29%，連四季加速）；FY27 產品營收指引上修至 $6.232B（+36%）；Q4 指引 +40–41%；NRR 129%。adj. EPS $0.57 略低於 $0.60。盤後 +7–10%，週漲 6.1%。**法說語氣：** 自信，明確把上修歸因於 AI workload。**被指派部位（成本 310，現價 293.19，−5.4%）** 往成本靠近。量化只有 3% HOLD（GAAP 虧損、Fwd P/E 93x）——這是量化分數看不到「營收加速」的典型例子。

### 3.3 其他

- **核電公投通過：** 行政院表態尊重，但核三重啟時程與程序未定。對 power 群組（全部美股）沒有直接影響；對台灣 AI 伺服器／半導體的電力供給敘事是長期正面。
- **ALKS：** 上週的 IV 跳升原因仍未找到。12/4 EVP 依 10b5-1 計畫賣出約 $2.2M；RBC 維持 Outperform $57。量化跌到 15% HOLD，**依規則 1 不再是 SP 候選**，第三筆 SP 的問題自動消失。
- **MU：** 12/17 盤後財報（日期仍有 12/23 的版本，以公司公告為準）；Goldman 升評 Buy；CEO 說供給緊到 2028。

---

## 4. 各產業簡評（週漲跌，11/27 → 12/4；台股括號為 12/7 單日）

| 群組 | 週漲跌（由低到高） | 一句話 |
|---|---|---|
| bigtech | **MSFT −8.7%**、NVDA −7.8%、AAPL −3.5%、META −0.5%、GOOGL +3.8%、AMD +6.3% | OpenAI 與內控同時打在最大的兩檔 |
| ram | 3260 +0.4%、WDC +8.1%、MU +12.4%、2344 +13.5%、2408 +16.4%（12/7 −4% 到 −5%） | 合約價仍在漲；12/17 MU 財報 |
| tw | 6669 −7.2%、2382 −2.9%、2317 +1.8%、2330 +3.7%、2303 +4.6%、2308 +6.7%、3711 +12.6%（12/7：2308 −8.3%、6669 −6.5%） | 伺服器（6669、2382）先跌——**NVDA 台灣出貨重查最直接的受影響者** |
| abf | SMCI +3.2%、8046 +5.2%、3044 +6.5%、3037 +22.0%（12/7：3037 −9.8%、8046 −9.5%） | 3037 一週內從 826 跌回 710 |
| aiinfra | VRT +7.2%、DELL +12.1%、ANET +12.2% | |
| saas | CRM −9.1%、NOW −9.0%、PCTY +3.1%、PLTR +3.3%、PAYC +4.5%、SNOW +6.1%、OKTA +10.1%、DDOG +12.5%、CRWD +23.1%、PANW +27.2%、**NET +29.4%** | 資安 vs 應用 SaaS，完全兩極 |
| optics | AAOI −4.0%、3008 +4.5%、FN +5.1%、COHR +9.2%、LITE +12.3% | |
| power | OKLO −5.2%、FSLR −0.1%、SMR +2.3%、CEG +4.2%、VST +5.2%、**BE +32.2%** | BE 是 SpaceX 報導 |
| leo | PL +1.0%、ASTS +4.1%、LUNR +4.7%、RKLB +9.9% | |
| defense | LMT +3.5%、GD +3.8%、RTX +3.9%、NOC +4.5% | |
| defsemi | MCHP +3.5%、MTSI +8.0% | |
| passives | 2327 +11.6%、2472 +13.3%、2492 +25.2%、6173 +26.5%、3026 +32.0%（12/7 −5% 到 −10%） | 高 beta，兩個方向都是 |
| siwafer | 5483 +4.9%、6182 +10.3%、3016 +11.0%、3532 +12.3%、6488 +13.1%（12/7 −5% 到 −9%） | |
| health | MDT −1.4%、ABBV −0.8%、LNTH +0.1%、LLY +2.3%、PGNY +4.1%、ALKS +4.2% | 跟 AI 不同步——兩個方向都是 |
| fins | MORN +0.7%、HOOD +1.7%、OWL +3.3% | |
| aiapps | UBER −3.1%、APP −2.9% | |

---

## 5. QM 掃描（`analyze.sh qm`，bigcap）

宇宙 8,587 → Stage 1 1,048 → Stage 2 **14 檔突破型態、7 檔 EP**。完整報告見同日的 QM Scan。

**🔴 本週觸發（9 檔）：** LH、COTY、KIDS、IDXX、**REGN**、PRVA、SWIM、LIVN、LTH。**醫療佔 6 檔。**
**❌ 踢出（19 檔）：** held 11 檔（SLN、VLTO、ADP、FSV、CHE、XERS、TGLS、KNSL、GLOB、GAP、MEDS）；broken／faded 8 檔（EG、ESRT、AXS、ASO、VIA、ADMA、CRI、HG）。**上週的保險群組 4 檔裡 3 檔破線**（EG、AXS、HG），KNSL held 畢業。

**觀察名單依產業（35 檔，≥ 25 門檻）：**

| 產業 | 檔數 | 名單 |
|---|---:|---|
| **Healthcare** | **17** | ALVO（EP）、ATRC（EP）、AZTA、EW、IDXX、KIDS、LH、LIVN、PEPG、PRVA、REGN、RYTM、SUPN、TFX、TGTX、TMDX、VCEL |
| Consumer Cyclical | 9 | CHPT（EP）、CROX、HTHT、KTB、LTH、SKY、VIK、VVV、WWW |
| Industrials | 4 | GHC、MAS、SWBI（EP）、SWIM |
| Technology | 4 | DOCU（EP）、PD（EP）、PUBM、WLTH（EP） |
| Consumer Defensive | 1 | COTY |

**解讀：**
- **醫療連續第四次在門檻以上居首**（11/07 10 檔 → 11/15 12 檔 → 11/28 15 檔 → 本週 17 檔，佔 49%），而且本週 9 檔觸發裡 6 檔是醫療——**不只是在整理，是在突破**。
- **觀察名單裡仍然沒有任何一檔 AI 硬體或資安**。資安本週漲 20–30% 是單日跳空，不是整理後的型態；QM 看到的是「穩定往上走的非 AI 產業」。
- **EP 7 檔全部不在財報窗口內**——催化劑需要人工確認（DOCU +14%、PD +15%、CHPT +30%）。

**評分最高：** SWBI 55% BUY（EP）、MAS 42% BUY、ALVO／WLTH 39% BUY、HTHT／SUPN 36% BUY。

**跟覆蓋池的交叉：** 覆蓋池仍沒有任何一檔在觀察名單上；但 **EW 本週加入 health 後，覆蓋池第一次有一檔在觀察名單上**（距觸發 −0.3%）。

---

## 6. 量化排序（`analyze.sh all`，0 錯誤）

| 代號 | 訊號 | 分數 | 備註 |
|---|---|---:|---|
| **CRM** | BUY | **62%** | EPS surprise +20%（含投資收益）、Fwd P/E 11.2x；見 3.1 |
| FSLR | BUY | 57% | 營收 −22.8%、Fwd P/E 6.5x |
| AAOI、BE、DELL | BUY | 51% | BE Fwd P/E 40x |
| 6173、WDC | BUY | 50% | |
| VRT、**NVDA**、RTX | BUY | 48% | NVDA 8.4x 不可用（內控缺失） |
| 3037、3711 | BUY | 47% | |
| ANET、3260、6669、MU、APP、CEG、VST | BUY | 46% | MU Fwd P/E 3.6x；⚠ 12/17 財報 |
| **MSFT**、GD | BUY | 44% | MSFT 週跌 8.7% 後 Fwd P/E 18.6x |
| DDOG 43%、SMCI 42%、AMD 41%、MCHP 41%、COHR／PLTR／LUNR／MORN 40% | BUY | | |
| LLY 38%、**MDT 37%**、OKTA 36%、NOC 35% | BUY | | **MDT 從上週 25% HOLD 升到 BUY** |

**墊底：** GOOGL 1%、3008 1%、5483 1%、SNOW 3%、3532 3%、RKLB 4%、UBER 4%、META 5%、2308 5%。（SNOW 的 3% 跟 3.2 的「連四季加速」放在一起看，就是量化分數的盲點。）

---

## 💵 選擇權收租候選

> 篩選邏輯：量化分數 × 年化權利金殖利率（30Δ，約 30 天到期）。
> 只列「看好、且波動大到權利金值得收」的名字。非投資建議。
> 美股全部 `SRC = IV`（無 `HV*`）；台股是 HV20 理論值。

### 先檢討：部位現在在哪

**11/07 批（12/4 到期）——8 筆全部價外到期 ✅：**

| 代號 | 履約價 | 12/4 收 | 緩衝 |
|---|---:|---:|---:|
| ANET | 160 | 196.05 | +22.5% |
| COHR | 175 | 244.30 | +39.6% |
| WDC | 245 | 315.64 | +28.8% |
| AMD | 415 | 451.14 | +8.7%（上週貼線 +2.3%） |
| NET | 250 | 384.01 | +53.6% |
| ALKS | 42.8 | 53.15 | +24.2% |
| MU | 630 | 727.08 | +15.4%（上週貼線 +2.7%） |
| 3037.TW | 666 | 788 | +18.3%（理論值；上週價內） |

**這一批是 11/07——AI 崩跌最深的那一週——開的。** 三週前 8 筆裡有 4 筆價內，最後全部收掉權利金。這是「在恐慌時賣 put」最好的結果，但要誠實記下：**救回來的原因是 AI 反彈，不是選股或分散**。

**11/15 批（12/18 到期）：**

| 代號 | 履約價 | 12/4 收 | 緩衝 | 狀態 |
|---|---:|---:|---:|---|
| ALKS | 44 | 53.15 | +20.8% | ✅ |
| DDOG | 170 | 186.54 | +9.7% | ✅（上週價內） |
| COHR | 198 | 244.30 | +23.4% | ✅ |
| BE | 173 | 215.51 | +24.6% | ✅（上週價內） |
| **CEG** | 264 | 248.05 | **−6.0%** | 🔴 唯一價內 |
| 3037.TW | 638 | 710（12/7） | +11.3% | ✅ 但 12/7 跌停，一週內從 +29% 縮到 +11% |

**11/21 批（12/18 到期）：** PCTY 164.5（186.60，+13.4%）✅、LLY 1,290（1,424.07，+10.4%）✅。
**11/28 批：** WDC 320 Covered Call（12/24 到期，現價 315.64，價外 1.4%）✅；CRWD 200 SP（12/31 到期，現價 267.31，+33.7%）✅。

**已被指派的股票（10/23 批）：**

| 代號 | 成本 | 12/4 收 | 未實現 | 上週 |
|---|---:|---:|---:|---:|
| WDC | 320 | 315.64 | **−1.4%** | −8.7% |
| MU | 820 | 727.08 | −11.3% | −21.1% |
| CRM | 240 | 180.23 | **−24.9%** | −17.4% |
| SNOW | 310 | 293.19 | −5.4% | −10.9% |
| PL | 12 | 11.31 | −5.8% | −6.7% |
| 3026.TW | 690 | 419.5（12/7） | −39.2%（理論值） | −48.8% |

**未平倉 SP 9 筆（若 CRWD 已開）：** 🅰 4 筆（COHR、BE、CEG、3037）、🆂 3 筆（DDOG、PCTY、CRWD）、🅷 2 筆（ALKS、LLY）。價內只有 CEG。**CRM 是唯一變差的被指派部位**（cRPO 指引）。

### 本週候選

**相關性標註：** 🅰 AI（含 AI 電力與受 OpenAI 直接影響的大型科技） ｜ 🆂 SaaS ｜ 🅷 醫療

| 代號 | 策略 | 量化分數 | IV | 30Δ 履約價 | 年化殖利率 | 相關 | 備註 |
|---|---|---:|---:|---:|---:|---|---|
| **MSFT** | **Sell Put** | 44% | 36% | **430** | 27% | 🅰 | **💰 IV/HV 1.36**。2020 年 3 月以來最差的一週，下跌來自 OpenAI 報導與 11 月 Microsoft 365 斷線，不是 MSFT 自己的財報或指引。被指派也願意長抱：覆蓋池名單、Fwd P/E 18.6x、分析師 54 位、目標價空間 +41%。財報約 1 月下旬，選 **1/8 或 1/15 到期**避開。⚠ MSFT 對 OpenAI 的曝險正是本週的風險來源——算 🅰，🅰 變 5 筆 |
| **MDT** | **Sell Put** | 37% | 27% | **90** | 18% | 🅷 | 11/28 剛通過四道、本週量化升為 BUY；IV/HV 1.11；財報在 2 月。殖利率剛好超過 15% 門檻——**買的是「跟 AI 不相關」，不是權利金**。🅷 變 3 筆 |
| DELL | Sell Put（**12/18 後**） | 51% | 77% | 325 | 64% | 🅰 | 上週列為「slot 空出後第一順位」。11/07 批到期後 🅰 已從 10 筆降到 4 筆，但本週的 OpenAI 報導**正好打在 DELL 的客戶風險上**（neocloud 的 OpenAI 合約）。IV/HV 0.64——權利金相對實際波動是**便宜**的，不是 💰。**等 12/18 那 4 筆 🅰 到期、並看完 ORCL 財報（雲端 backlog 能不能轉成營收）再開** |

**刻意不列（INCOME 高）：**

- **AAOI（INCOME 58.5，第 1）、LUNR（43.8）**：毛利率為負，不符合「被指派也願意長抱」。
- **6173、3037、3026、3711、6669、3260、3044、2408、2327**：台股 HV 理論值，HV%ile 79–99（被兩週大漲大跌灌大）；12/7 剛跌停，**NVDA 台灣出貨重查的範圍還沒公開**。**台股收租繼續暫停。**
- **BE（41.0）**：已有 173 的 SP；本週 +32% 來自未經公司確認的 SpaceX 報導，IV/HV 0.64。
- **WDC SP、MU**：手上已有現股；MU 另有 ⚠E（12/17）。
- **COHR、VRT、LITE、AMD、ANET、OKLO、SMCI、VST、CEG**：🅰 同因子；COHR、CEG 已有部位。LITE 是 MRVL 併購標的。
- **NVDA（26.4）**：四道檢查暫停，**而且本週管理層正式承認內控重大缺失**。
- **CRM（BUY 62%，覆蓋池第一）**：手上已有 240 的現股，再賣 170 的 put 等於加碼同一檔；cRPO 減速是本業訊號。
- **NOC（💰 IV/HV 3.89）**：IV 84% 但 HV20 只有 22%、HV%ile 15，重抓仍是同樣數字，**找不到任何對應事件**——疑似週末報價異常（深價內／零成交的 strike 推出的 IV），**不列**，週一盤中再確認。
- **FSLR（BUY 57%，42%）**：營收 −22.8%、政策驅動；🅰 歸類有爭議（本週跟 AI 不同步），但量化高分主要來自 Fwd P/E 6.5x，**本週不夠理由加一個新類別**。
- **LLY 💰（26%）**：已有 1,290 的 SP，同一檔不加。
- **PL ⚠E（12/11）**；**NET、MTSI** 是 HOLD → 只能 CC，手上沒有現股。

**被指派部位的處理：** **WDC 現價 315.64 已經貼近成本 320**——12/24 的 320 CC 若被叫走，就是保本＋權利金出場。MU（距成本 11%）、SNOW（5%）**等 12/17 MU 財報、SNOW 再漲一段**再考慮在成本賣 CC。CRM（25%）不動。

**本週重點：** **MSFT 430 Sell Put** 是本週唯一同時符合「💰、財報不在期間內、被指派也願意長抱、下跌原因不是本業」的名字。**MDT 90** 是為了分散——權利金不高，但它是覆蓋池裡少數真正跟 AI 不同步的 BUY。**DELL 分數最高但刻意延後**：不是 🅰 slot 的問題（已經空出來了），而是本週的新資訊（OpenAI 營收）直接指向它的客戶。

**本週不建議收租：** RTX（18%）、GD（13%）、LMT（22% 但 BUY 33%）、AAPL（💰 但 18%、BUY 33%）、MORN（💰、23%、規模小）、EW（17%）、REGN（24%，PTAB 二元事件）——國防與醫療的 IV 只有 22–36%，**是因為沒有權利金，不是因為不看好**。

### 待決的流程規則（第三週提出）

**「同一相關類別同時未平倉的 SP 不超過 N 筆」。** 本週的數字：🅰 4 筆（若開 MSFT 為 5）、🆂 3 筆、🅷 2 筆（若開 MDT 為 3）。11/07 批的結果證明了這條規則的兩面：**集中在 🅰 的 8 筆三週前看起來是災難，最後全部收回**——但如果 AI 沒有反彈，就是 8 筆同時被指派。**建議 N = 5**（🅰 本週剛好到上限），並寫進 `weekly-scan` skill 的挑選規則。**需要你決定。**

---

## 7. 工具修正

本週無程式修改。`analyze.sh all` 0 錯誤；美股選擇權全部 `SRC = IV`。

**新發現的問題：** NOC 的 IV 84% vs HV20 22% 看起來是週末抓取時 ATM 附近 strike 沒有成交、`mid_price()` 退回 last price 推出的 IV。上週加的 `MAX_SPREAD` 只擋過寬價差，**擋不住「bid/ask 都是 0、只剩過期 last」的情況**。下週若重現，在 `vol_metrics.py` 加一條 IV/HV > 3 的 sanity check（標成 `IV?`）。

---

## 8. 覆蓋池調整

### ➕ 新增

- **EW → health。** QM 醫療群聚（連四次居首）提名，四道檢查：
  - **產業 ✅：** TAVR 手術量成長、適應症擴大（PARTNER 3 七年耐久性資料）；TMTT（經導管二尖瓣／三尖瓣）+44.8%，是成長最快的結構性心臟子市場。
  - **分析師 ✅（有爭議）：** 多方——TD Cowen 升 Buy、Leerink 升 Outperform，論點是 TAVR 新一輪成長週期與 TMTT。空方——Wolfe 的「美國 TAVR 從兩家變四家」（來源偏舊 ⚠）、歐洲受惠於競爭者退出的效果結束。**股價 107.67 已高於共識公允價 ~$99**，空間來自 TMTT 是否持續超預期。
  - **法說 ✅：** 全年銷售指引上修至 ~11.5%、TAVR 9–9.5%、TMTT 目標上修到 $780–790M。
  - **管理層 ✅：** 連續上修、指引區間收窄——偏保守型。
  - **估值（次要）：** Fwd P/E 31x、量化 27% HOLD。貴，但不是論點的一部分。
  - **加入理由之一是分散：** 醫材跟 MDT 同一個手術量週期，跟 AI 不同步。

### ⏸ 延後

- **REGN：** QM 本週已觸發（+2.6% 越過 base high）。產業（Dupixent 全球季營收 ~$6.5B、Sanofi 開發餘額償清後利潤分成提高）✅、法說（Eylea HD 需求季增 >20%）✅；但 **Eylea HD '036 專利 PTAB 12/4 剛完成言詞辯論、裁決在 2027 年 3 月初**——Jefferies 估勝訴機率 60–70%，這是一個二元事件；且共識目標價（~$857）**低於**現價 1,018。**等 1 月下旬 FY27 指引與 3 月 PTAB 裁決**後再跑一次。

### ⏸ 維持

- **NVDA：四道檢查暫停。** 新的重啟條件：10-Q 實際提交 + 內控缺失補救計畫（見 2.1）。
- **CRM、SNOW：** 財報後各自的論點都還成立（CRM 本業沒壞、SNOW 加速），不動。

### ➖ 移除

無。

---

## 9. 下週觀察清單

| 日期 | 事件 | 看什麼 |
|---|---|---|
| 12/8–9 | **FOMC** | 25bp 已定價；點陣圖與 1 月是否再升 |
| 12/9–14（未確認） | **ORCL 財報** | 雲端 backlog 能否轉成營收——OpenAI 是 ORCL 最大的合約對手 |
| 12/10 | 11 月 CPI；ERCOT 資料中心審查報告 | |
| 12/11 | ANT 可能納入 Russell 1000；**PL 財報** | 被指派部位 |
| 持續 | **NVDA 10-Q 提交**（延長期內） | 內控缺失的範圍、台灣出貨的客戶是否具名 |
| 持續 | OpenAI 對 WSJ 報導的回應 | |
| 12/17 | **MU 財報** | 被指派部位（成本 820）；合約價與 HBM 指引 |
| 12/18 | 11/15、11/21 批到期 | CEG 264 價內；3037 638 緩衝 +11% |
| 12/24 | WDC 320 CC 到期 | 現價 315.64，可能被叫走 = 保本出場 |
| 12/31 | CRWD 200 SP 到期 | |
| 2027/1 下旬 | MSFT、REGN 財報與指引 | |
| 2027/3 初 | REGN '036 專利 PTAB 裁決 | |

---

## ⚠️ 限制

- 美股選擇權報價是週五收盤；週一開盤前確認 MSFT／MDT 的實際 bid/ask。
- NOC 的 IV 疑似資料異常，未查到原因。
- OpenAI 營收數字來自 WSJ 單一報導，年化營收是估計值；OpenAI 未回應。
- NVDA 12b-25 的內容來自二手報導，未讀到原始文件。
- BE 的 SpaceX 案為媒體報導，公司未確認。
- ORCL 財報日期各家不一（12/9、12/10、12/14）。
- EW 的空方論點（Wolfe）來源偏舊；共識公允價來自 Simply Wall St 彙整。
- 台股部位與殖利率都是 HV 理論值；12/7 台股收盤資料來自 Yahoo，盤中跌幅來自即時新聞。
- 本報告由 Anthropic 的 Claude 協助撰寫，對 ANT 只做事件描述。
- 量化分數看不到會計調查、內控、政策風險。

---

## 資料來源

**宏觀與市場**
- [US Weekend Wrap 5 Dec 2026: S&P 500 flat](https://swingfolio.com/daily/us/2026-12-05/weekend)
- [US Stock Market Weekly Wrap: Nasdaq Gains 0.2% as US Payrolls Contract by 6,000](https://hdfcsky.com/news/nasdaq-gains-0-2percent-weekly-as-us-payrolls-contract-by-6000-and-ai-concerns-intensify)
- [LPL Weekly Market Performance, December 4, 2026](https://www.lpl.com/research/blog/weekly-market-performance-december-4-2026.html)
- [Fed rate hikes: November jobs report reshapes 2027 outlook (TheStreet)](https://www.thestreet.com/fed/december-fed-rate-hike-2027-forecast-november-jobs)
- [Kalshi: Fed Meeting December 2026](https://kalshi.com/markets/kxfeddecision/fed-meeting/kxfeddecision-26dec)
- [Fed Rate Hike Set for Wednesday as Payrolls Fall 6,000](https://pomegra.io/news/fed-rate-hike-set-for-wednesday-as-payrolls-fall-6000)
- [Chip Stocks Just Fell More Than 10% for a Second Straight Month, a First Since 2008](https://247wallst.com/investing/2026/12/01/chip-stocks-just-fell-more-than-10-for-a-second-straight-month-a-first-since-2008/)

**NVDA**
- [Nvidia delays SEC quarterly report as it investigates "material weaknesses" (CBS News)](https://www.cbsnews.com/news/nvidia-delays-sec-quarterly-report-material-weaknesses-internal-controls-jensen-huang/)
- [Nvidia Delays 10-Q, Flags Taiwan Shipments and Weak Controls](https://aiweekly.co/alerts/nvidia-delays-10-q-flags-taiwan-shipments-and-weak-controls)
- [Nvidia files late 10-Q, cites control weaknesses (CASRAI)](https://casrai.org/news/nvidia-12b-25-late-10-q-material-weaknesses-huang-probe-taiwan-shipments-2026)
- [Nvidia CEO Jensen Huang testifies before US Senate: Key takeaways (Al Jazeera)](https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways)
- [Senators say Huang prioritized Nvidia profit over national security (CFO Dive)](https://www.cfodive.com/news/senators-say-huang-prioritized-nvidia-profit-over-national-security/876363/)

**OpenAI / MSFT**
- [Neoclouds, chip stocks plunge as WSJ reports OpenAI fourth-quarter revenue weakness (CNBC)](https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html)
- [OpenAI revenue worries rattle AI trade (Yahoo Finance)](https://finance.yahoo.com/markets/article/openai-revenue-worries-rattles-ai-trade-chips-and-neocloud-stocks-tumble-132809991.html)
- [Microsoft just had its worst week since March 2020](https://thecompanychronicle.com/story/microsoft-worst-week-since-march-2020-8-7-percent-december-6-2026)
- [Microsoft Stock Just Lost $320 Billion in a Week (Motley Fool)](https://www.fool.com/investing/2026/12/05/microsoft-stock-just-lost-usd320-billion-in-a-week-more-than-nvidia-here-s-what-investors-should-do/)

**台股與選舉**
- [台股開高走低收盤大跌1079點、收40963點 外資賣超放大到412億元](https://www.cmmedia.com.tw/home/articles/64264)
- [週五殺千點、全週仍漲4.21%：台股W49](https://vocus.cc/article/6b153f66fd897800019976c8)
- [台股暴跌逾2,000點摜破4萬點及年線（聯合報）](https://udn.com/news/story/7251/9924263)
- [12/7 台股早盤重挫逾 2,000 點，輝達內控風波延燒](https://applealmondrealty.com/posts/56068)
- [台股選後首日狂漲逾千點（聯合報）](https://udn.com/news/story/12806/9909989)
- [九合一選舉開票結果 縣市長完整當選名單（中央社）](https://www.cna.com.tw/news/aipl/202611285005.aspx)
- [公投 2026最新進展：廢除非核家園案743萬票同意通過](https://n.yam.com/Article/20261129726429)

**財報與個股**
- [Salesforce stock sinks 10% on weak earnings and revenue forecast (CNBC)](https://www.cnbc.com/2026/12/02/salesforce-crm-q3-earnings-report-2027.html)
- [Salesforce Q3 FY27 slides: record results, shares sink on outlook (Investing.com)](https://www.investing.com/news/company-news/salesforce-q3-fy27-slides-record-results-ai-surge-shares-sink-on-outlook-93CH-5062908)
- [Snowflake (SNOW) Q3 earnings report 2027 (CNBC)](https://www.cnbc.com/2026/12/02/snowflake-snow-q3-earnings-report-2027.html)
- [Snowflake Q3 earnings: product revenue up 45% (StockTitan)](https://www.stocktitan.net/news/SNOW/snowflake-reports-financial-results-for-the-third-quarter-of-fiscal-ddl6hqg15r56.html)
- [The NSA just issued a chilling security warning. CrowdStrike, Cloudflare and Palo Alto stocks are soaring](https://finance.yahoo.com/markets/article/the-nsa-just-issued-a-chilling-security-warning-crowdstrike-cloudflare-and-palo-alto-networks-stocks-are-soaring-102536720.html)
- [Why are Cloudflare, CrowdStrike and other cybersecurity stocks rallying? (Invezz)](https://invezz.com/en-ae/news/2026/12/03/why-are-cloudflare-crowdstrike-and-other-cybersecurity-stocks-rallying/)
- [Why Bloom Energy Exploded Higher Today (Motley Fool)](https://fool.com/investing/2026/12/01/why-bloom-energy-exploded-higher-today)
- [Bloom Energy stock surges on SpaceX's $24bn AI data center project](https://beinsure.com/news/bloom-energy-stock-surges-on-spacexs-24bn-ai-data-center-project/)
- [Micron Earnings Preview: Goldman Sachs Upgrades MU Stock to Buy](https://www.fxleaders.com/news/2026/12/03/micron-earnings-preview-goldman-sachs-upgrades-mu-stock-to-buy-as-ceo-signals-tight-memory-supply-until-2028/)
- [Micron pulls back from mobile DRAM as DRAM contract prices rise 15% to 20%](https://theinference.org/article/micron-pulls-back-from-mobile-dram-as-dram-contract-prices-rise-15-to-20-before-its-dec-17-print)
- [Oracle Earnings Date: Next Report, Guidance and What to Watch](https://www.cmelitegroup.com/knowledge-hub/oracle-earnings-date/)
- [Insider Selling: Alkermes EVP Sells $2.2M in Stock (MarketBeat)](https://www.marketbeat.com/instant-alerts/insider-insider-selling-alkermes-nasdaq-alks-evp-sells-221538570-in-stock-2026-12-04/)
- [Alkermes Keeps "Outperform" Rating at RBC](https://www.defenseworld.net/2026/12/01/alkermes-nasdaqalks-stock-keeps-outperform-rating-at-royal-bank-of-canada.html)

**醫療（EW／REGN 四道）**
- [Leerink upgrades Edwards Lifesciences on TAVR momentum (Investing.com)](https://www.investing.com/news/analyst-ratings/leerink-upgrades-edwards-lifesciences-stock-rating-on-tavr-momentum-93CH-4811265)
- [Edwards Lifesciences upgraded to Buy by TD Cowen on TAVR growth](https://m.investing.com/news/analyst-ratings/edwards-lifesciences-stock-rating-upgraded-to-buy-by-td-cowen-on-tavr-growth-93CH-4439174?ampMode=1)
- [Edwards Lifesciences (EW) cut by Wolfe Research on risk of US TAVR disappointing](https://www.streetinsider.com/Analyst+Comments/Edwards+Lifesciences+(EW)+cut+by+Wolfe+Research+on+risk+of+US+TAVR+disappointing/22460647.html)
- [Edwards Lifesciences Stock Forecast (Simply Wall St)](https://simplywall.st/stocks/us/healthcare/nyse-ew/edwards-lifesciences/future)
- [Regeneron at Jefferies conference: growth, patents and pipeline](https://www.investing.com/news/transcripts/regeneron-at-jefferies-conference-growth-patents-and-pipeline-93CH-5033320)
- [Regeneron Maps DUPIXENT Defense and 2027 Pipeline Plans](https://www.tradingview.com/news/marketbeat:c51c59ec4094b:0-regeneron-pharmaceuticals-maps-dupixent-defense-next-gen-treatments-and-2027-pipeline-plans/)
- [Medtech faces one more soft quarter before stronger 2027](https://www.briefs.co/news/medtech-faces-one-more-soft-quarter-before-stronger-2027-out/)
