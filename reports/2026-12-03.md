# 美股記憶體 / AI 硬體 / Mag 7 追蹤報告
日期：2026-12-03
執行時間：台灣時間 08:00（涵蓋 12/2 美股交易日、盤後與 12/3 亞股開盤前）

今日主要參考來源：Yahoo Finance（收盤價、AlphaCheck 市場專欄、Stocktwits 轉載）、Nasdaq.com（官方收盤與盤後價）、StockAnalysis（交叉驗證）、Bloomberg（標題）、24/7 Wall St.（引述 Reuters／Bloomberg）、Motley Fool、Zacks、Parameter、Gotrade、XenoSpectrum、DigitalToday、Herald Business、Seoul Economic Daily、FN News、TraderFactor、Univest、Wisevoter（引述 TrendForce）。Reuters 網域搜尋與 WSJ/MarketWatch 網域搜尋今日被代理拒絕，只能用轉載；ForexFactory 頁面無法讀取、FinancialJuice 只有登入頁，總經資訊以 TraderFactor、Univest 補充。
收盤價核對：MU $719.51（−1.65%）、SNDK $90.07（−4.05%）— Yahoo 與 Nasdaq 官方收盤一致；SNDK 與 StockAnalysis 也一致，但 StockAnalysis 的 MU 列為 $729.42（−0.30%），和 Yahoo、Nasdaq 相差 1.4%，判定為 StockAnalysis 資料異常，以 Nasdaq 官方收盤 $719.51 為準。儀表板 prices.json 原本停在 12/1，已手動重跑 Actions「Daily price update」，12/2 收盤已同步（MU $719.51、SNDK $90.07）；但 SNDK 歷史序列缺少 11/20~12/1 共 8 個交易日，導致儀表板 SNDK 1 日漲跌顯示 −4.58%（正確為 −4.05%），5 日漲跌也失真，需修正資料抓取程式。

## 1. 今日重點摘要

- **AI 晶片股三連漲後回吐，費半 −2.59%**：12/2（週三）費半收 9,626.80。NVDA −3.16% 收 $151.72，MU −1.65% 收 $719.51，SNDK −4.05% 收 $90.07，ARM −3.15%、ASX −3.88%、TSM −2.04%。大盤相對抗跌：S&P 500 −0.04% 收 7,401.26，Nasdaq −0.45% 收 24,689.01。Yahoo AlphaCheck 統計，11/20 低點到 12/1，費半成分股市值合計回升逾 $2 兆，NVDA 單檔回升約 $7,500 億，這次屬於獲利了結。
- **輝達涉中國走私調查，消息互相矛盾**：Reuters（12/2，引述 Bloomberg）報導聯邦檢察官向輝達發出傳票，追查先進晶片流入中國，案件涉及一家美國伺服器商的產品與新加坡雲端業者 Megaspeed；輝達表示配合所有政府要求。但 Bloomberg 隨後下標「Blanche 稱司法部並未就晶片銷售調查輝達」（只取得標題，內文無法讀取）。黃仁勳週二閉門作證近 12 小時，**今晚（12/3）在參院銀行委員會公開作證**。另有報導指中國大型網路平台正把部分 2027 年支出從輝達轉向本土供應商。
- **美光 CEO：2027、2028 年比 2026 年更緊**：MU CEO Mehrotra 在 UBS 科技大會（12/1）表示，上季揭露的 26 份策略客戶協議已有追加，部分延長到 2031 年以後；後期簽約客戶接受較高的價格上限，並設有價格下限，而這個下限的毛利率「高於過去的高峰毛利率」。合約為 take-or-pay 並收現金訂金，前 26 份合約已帶來 $320 億訂金與財務承諾。位元供給每年成長約 20% 出頭。CFO Murphy 表示 MU 本益比不到 4 倍，$350 億庫藏股最早可在 12/9 開始執行（Yahoo/Stocktwits）。
- **MRVL 財報後震盪但收平**：3Q FY27 營收 $32 億創新高（年增 52%），並把 FY28 營收目標上調至「超過 $220 億」（成長逾 80%），比兩個月前投資人日的目標高出 $20 億以上。盤中一度跌約 6%（市場疑慮擬議的 Lumentum 合併案），終場 +0.16% 收 $153.92。執行長 Murphy 表示「已不再有獨立 UAL 交換器的市場」，客戶轉向乙太網路 scale-up（Motley Fool）。
- **HBM 漲價預測再升溫**：TrendForce 預估 2027 年 HBM 平均售價上漲 122%，主要來自 HBM4 等高階產品；Samsung、SK Hynix 明年 HBM 產能「實質售罄」（Wisevoter 引述）。KB 證券預估，三大廠 HBM 占 DRAM 晶圓比重將從 2026 年的 22% 升至 2027 年的 32%。
- **NAND 前景仍是分歧點**：Counterpoint 統計 3Q26 全球 NAND 營收創新高，季增 23%（價格 +16%、出貨 +6%）；但 TrendForce 11 月中預估 1Q27 NAND 合約價下跌 0~5%，到 4Q27 累計下跌 20~25%。SNDK 跌幅明顯大於 MU，反映市場對 NAND 的疑慮較深。
- **總經：Fed 下週升息幾成定局**：10 年期美債殖利率維持 5% 以上，美元指數約 104.75，USD/JPY 約 160.7（日圓干預風險）。Polymarket 對 12/8-9 FOMC 升息 1 碼的機率約 94.5%（11/29 數據），Waller 據報提到可考慮升 2 碼。今晚 ISM 服務業（預估 54.6）、週五非農（預估約 9 萬人、失業率 4.1%）。
- **Alphabet 自由現金流連兩季轉負**：3Q26 資本支出 $514 億，高於營業現金流 $423 億，自由現金流 −$91 億（2Q 為 −$59 億）；2026 年 capex 指引 $1,950~2,050 億，管理層稱 2027 年會「高很多」。GOOGL −2.78% 收 $291.63，是 Mag 7 當日最弱。這對記憶體需求是利多，但市場開始質疑 AI 支出的回報（Motley Fool）。
- **韓股 12/2 收紅**：Samsung 收 ₩195,500（+1.19%）、SK Hynix 收 ₩1,291,000（+2.46%），外資單日買超逾 3 兆韓元（FN News）。Kioxia 收 ¥9,644（+1.73%）。今早要觀察美股晶片股回檔對韓股的影響。

## 2. 個股最新消息

### SNDK / SanDisk
- **最新消息**：三連漲後重挫，跌幅居記憶體股之首；MarketBeat 下標「分析師降評」，但無法取得是哪家券商與目標價。
- **股價**：12/2 收盤 $90.07（−4.05%），盤中區間 $86.01~$92.80，成交量約 1.17 億股。盤後約 $88.00（−2.3%，Nasdaq 盤後價）。
- **重要新聞摘要**：Parameter（12/2）指出 SNDK 盤中一度跌 5.18% 至 $89.01，原因是輝達調查消息拖累 AI 股，加上 TrendForce 的 NAND 跌價預測。SNDK 今年仍上漲約 200%，但過去一個月跌約三分之一，52 週區間 $23.46~$294.30（分割調整後），市值約 $1,069 億。8 拆 1 分割在 11/19 生效。1Q FY27 資料中心營收 $48 億（季增 61%），2Q FY27 營收指引 $122~126 億（24/7 Wall St.）。管理層將出席 UBS 大會。
- **解讀**：基本面數字仍強（指引季增明顯），但市場正在提前反映 2027 年 NAND 跌價。SNDK 又在 $94 附近受壓回落，第四次挑戰失敗；跌幅是 MU 的兩倍多，說明 NAND 的 beta 更高、市場信心更薄。
- **對股價可能影響**：短線偏空；盤後再跌至 $88，$85~86（12/1、12/2 盤中低點）是第一道支撐。
- **觀察重點**：UBS 大會的管理層說法、降評券商身分與理由、TrendForce 12 月 NAND 合約價、YMTC 擴產。

### MU / Micron
- **最新消息**：CEO 在 UBS 大會釋出長約與供給吃緊訊號，股價仍跟著族群回檔。
- **股價**：12/2 收盤 $719.51（−1.65%），盤後約 $713.17（−0.88%，Nasdaq 盤後價）。
- **重要新聞摘要**：
  - Mehrotra（12/1）：26 份策略協議已有追加，部分超過 2031 年；2027、2028 年比 2026 年更緊；價格下限的毛利率高於過去高峰毛利率；位元供給每年成長約 20% 出頭（Yahoo/Stocktwits）。
  - CFO Murphy：華爾街預估 FY27 capex 約 $550 億，近一半用在廠房建設（FY26 約三分之一）；愛達荷 ID1、Tongluo 2027 年中投產，日本與 ID2 2028 年中投產。
  - Zacks（12/2）：MU 三個月跌 23.6%，但前瞻本益比只有 3.94 倍（產業 16.25 倍）；1Q FY27 指引營收 $615 億 ±$15 億、EPS $38.15 ±$1；HBM 2027 年大部分位元已售罄。Zacks 評等 #3（持有）。
- **解讀**：管理層把「價格下限」與「take-or-pay＋訂金」講得更清楚，直接回應市場最擔心的「2027~2028 年跌價」問題。股價只小跌 1.65%，守住 $700 關卡，相對 SNDK 抗跌。
- **對股價可能影響**：中性偏多；$700 是短線多空分界，12/9 庫藏股窗口開啟與 12/17 財報是下一階段的催化劑。
- **觀察重點**：12/17 FQ1 FY27 財報、新增長約的價格條件、庫藏股實際執行節奏。

### DELL / Dell
- **最新消息**：今日暫無重大個股新聞，逆勢續漲。
- **股價**：12/2 收盤 $357.15（+1.17%），連續第三天上漲。
- **重要新聞摘要**：沒有新消息，仍延續上季財報 AI 伺服器營收倍增、上調全年出貨展望的效應（Nasdaq/Zacks 舊聞）。
- **解讀**：晶片股回檔時 DELL 逆勢上漲，代表資金從上游晶片轉往系統整合商。
- **對股價可能影響**：中性偏多。
- **觀察重點**：AI 伺服器訂單積壓、記憶體成本上升對毛利的壓力。

### ARM / Arm
- **最新消息**：今日暫無重大個股新聞。
- **股價**：12/2 收盤 $173.82（−3.15%）。
- **重要新聞摘要**：跟著 NVDA 與費半回檔；市場仍在討論 Arm 能否在短期內把 AI 需求變現（Yahoo Finance 舊聞）。
- **解讀**：ARM 本益比高、對 AI 情緒敏感，族群回檔時跌幅與 NVDA 相當。
- **對股價可能影響**：短線偏弱。
- **觀察重點**：資料中心 CPU（Neoverse）授權進度、軟銀相關消息。

### MRVL / Marvell
- **最新消息**：財報後第一個交易日，盤中大跌後收平。
- **股價**：12/2 收盤 $153.92（+0.16%），盤中一度約 −6%。
- **重要新聞摘要**：3Q FY27 營收 $32 億（年增 52%）；FY28 營收目標上調至「超過 $220 億」；長期 EPS 目標為 2030 年單獨營運「超過 $30」，若合併 Lumentum 則「超過 $35」；客戶轉向乙太網路 scale-up，Marvell 已把 UAL 團隊轉往乙太網路（Motley Fool）。
- **解讀**：營收目標大幅上調是明確利多，但 Lumentum 合併案的稀釋與整合疑慮壓抑股價。盤中跌 6% 後收平，代表低檔有買盤承接。
- **對股價可能影響**：中性偏多；財報後目標價調整可能陸續出爐。
- **觀察重點**：分析師目標價調整、Lumentum 合併的條件與股東反應、光通訊與客製化 ASIC 訂單。

### NVDA / NVIDIA
- **最新消息**：傳票消息拖累，黃仁勳今晚參院公開作證。
- **股價**：12/2 收盤 $151.72（−3.16%），結束三連漲。
- **重要新聞摘要**：Reuters（引述 Bloomberg）報導聯邦檢察官就晶片流入中國案件對輝達發出傳票，涉及美國伺服器商與新加坡 Megaspeed；Bloomberg 隨後下標副司法部長 Blanche 稱司法部並未就晶片銷售調查輝達（只有標題）。輝達法務長 Tim Teter 12/2 在眾院出席；12/1 輝達宣布將在美國投入最多 $5,000 億建置先進運算基礎設施，TSMC 列為合作夥伴（Gotrade）。另有報導指中國大型網路平台正把部分 2027 年支出轉向本土供應商（24/7 Wall St.）。
- **解讀**：監管消息互相矛盾，市場先賣再說。今晚公開作證若沒有新的負面內容，有機會止跌；中國客戶轉單則是較長期的營收風險。
- **對股價可能影響**：短線波動加大，偏空。
- **觀察重點**：12/3 參院作證內容、司法部正式說法、中國市場營收占比。

### TSM / TSMC
- **最新消息**：今日暫無重大個股新聞，跟著族群回檔。
- **股價**：12/2 收盤 $370.61（−2.04%）。
- **重要新聞摘要**：24/7 Wall St.（12/2）整理，分析師平均目標價 $586.69（6 強力買進、14 買進、1 持有）；4Q 營收指引 $523~543 億，營業利益率 56.5~58.5%；10 月營收年增 59.7%；HPC 占 3Q 營收 68%，2 奈米占晶圓營收 8%。輝達 $5,000 億美國投資計畫列 TSMC 為夥伴，TSMC 前三座亞利桑那廠將創造 6,000 個直接製造職缺（Gotrade）。
- **解讀**：基本面穩健，回檔主要是族群因素；距 52 週高點 $487.47 仍有約 24% 落差。
- **對股價可能影響**：中性。
- **觀察重點**：11 月營收（約 12/10 公布）、CoWoS 擴產、2 奈米毛利稀釋。

### ASX / ASE Technology
- **最新消息**：今日暫無重大個股新聞。
- **股價**：12/2 收盤 $33.96（−3.88%）。
- **重要新聞摘要**：跟著 AI 硬體族群回檔，沒有個股消息。
- **解讀**：先進封裝需求沒有改變，跌幅屬於高 beta 的族群波動。
- **對股價可能影響**：中性。
- **觀察重點**：11 月營收、CoWoS 外包與先進封裝報價。

### Kioxia
- **最新消息**：今日暫無重大更新。
- **股價**：12/2 東京收盤 ¥9,644（+1.73%）。
- **重要新聞摘要**：回顧 10/30 財報：10~12 月營收預估 ¥2.5 兆（季增 0.8%），出貨大致持平；2027 年產能幾乎全數分配完畢，2028 年出貨已有遠超過 50% 以長約鎖定（XenoSpectrum）。YMTC 在 2Q26 出貨量已超越 Kioxia（Counterpoint/SCMP）。
- **解讀**：營收成長放緩加上中國競爭，是 Kioxia 的兩大壓力，但長約覆蓋率高，可降低跌價衝擊。
- **對股價可能影響**：中性。
- **觀察重點**：今日東京開盤是否跟美股回檔、TrendForce NAND 合約價。

### Samsung Electronics
- **最新消息**：外資大買，股價續漲，接近 ₩200,000。
- **股價**：12/2 收盤 ₩195,500（+1.19%）。
- **重要新聞摘要**：外資 12/2 買超韓股逾 3 兆韓元，散戶趁反彈賣出（FN News）；TrendForce 稱 Samsung 與 SK Hynix 明年 HBM 產能實質售罄。Samsung 簽有 10 個主要客戶長約（ChosunBiz，經 24/7 Wall St.）。
- **解讀**：外資回補是關鍵支撐；今早要觀察美股晶片股回檔後，₩200,000 前的賣壓。
- **對股價可能影響**：短線可能小幅回檔。
- **觀察重點**：₩200,000 關卡、HBM4 給輝達的驗證進度。

### SK Hynix
- **最新消息**：股價連續上漲，HBM 漲價預測帶來支撐。
- **股價**：12/2 收盤 ₩1,291,000（+2.46%）；美國 ADR（SKHY）12/1 收 $133.98（+5%）。
- **重要新聞摘要**：11 月全月下跌 15%；有研究機構認為記憶體價格會在 2028 年見頂，目前在「第七局中段」，偏好 SK Hynix、Samsung、Kioxia 勝過美國同業。SK Hynix 與 14 家主要客戶簽有長約（24/7 Wall St.）。3Q26 營收逾 104 兆韓元，營業利益率 48.6%。
- **解讀**：HBM 定價權最強，與 MU 同屬記憶體中最穩健的標的。
- **對股價可能影響**：中性偏多，今早可能先跟著美股回檔。
- **觀察重點**：HBM4 量產與 2027 年價格談判。

## 2-A. Mag 7 科技巨頭追蹤

| 公司代號 | 近期動態 | 股價（12/2 收盤，參考值） | 解讀 |
|---|---|---|---|
| AAPL | 今日暫無重大更新；巴菲特辭世後，市場關注波克夏持股動向 | $350.95（−0.07%） | 記憶體漲價影響 iPhone／Mac 成本，對記憶體需求影響中性 |
| MSFT | 今日暫無重大更新 | $476.54（+0.23%） | Azure capex 仍是 AI 伺服器需求的主力之一 |
| GOOGL | 3Q 自由現金流 −$91 億，連兩季轉負；2026 capex $1,950~2,050 億，2027 年「高很多」 | $291.63（−2.78%） | 對記憶體／AI 伺服器是直接利多，但市場開始為 AI 支出回報打折 |
| AMZN | 今日暫無重大更新（前日推出 Trainium3SR） | $262.47（0.00%） | 自研加速器帶動 HBM 與客製化 ASIC 需求（MRVL 受惠） |
| META | 今日暫無重大更新 | $646.30（−0.26%） | capex 維持高檔 |
| NVDA | 傳票消息、黃仁勳 12/3 參院作證、$5,000 億美國投資計畫 | $151.72（−3.16%） | 監管風險是 AI 硬體族群目前最大的情緒變數 |
| TSLA | 今日暫無重大更新 | $424.59（+0.03%） | 和記憶體清單連動較低 |

**Mag 7 共同觀察**：七雄當天除 GOOGL、NVDA 外幾乎持平，代表賣壓集中在半導體，而不是整體科技股。Alphabet 用發債和增資支撐 capex，S&P Global 估計六大雲端業者 2027 年 capex 約 $1.5 兆（2026 年約 $8,700 億，Zacks 引述），記憶體需求在 2027 年仍有支撐。但自由現金流轉負，讓「AI 支出是否可持續」的疑問浮上檯面，這是記憶體股本益比被壓在個位數的主因之一。個股當日收盤總覽以儀表板網頁為準。

## 3. 產業共同趨勢

- **DRAM／HBM**：MU 稱 2027、2028 年供給比 2026 年更緊，且長約延伸到 2031 年以後；TrendForce 預估 2027 年 HBM 平均售價上漲 122%；KB 證券預估 HBM 占 DRAM 晶圓比重從 22% 升至 32%，HBM 排擠一般 DRAM 產能，持續支撐 DRAM 價格。CXMT 3Q26 DRAM 營收市佔升至 9%（去年 5%），1~9 月營收年增 738.5%；摩根士丹利預估 CXMT 2028 年月產能達 50 萬片，約占全球 DRAM 產能 15%（DigitalToday）。
- **NAND**：3Q26 全球 NAND 營收季增 23%，創新高（Counterpoint）；但 TrendForce 預估 1Q27 合約價下跌 0~5%，2027 年全球 NAND 供給成長 25~30%，下跌趨勢從 2Q27 開始。**YMTC／長江存儲**：2Q26 出貨市佔 14%（Counterpoint）至 16.5%（SCMP），已超越 Kioxia、居第三，但營收排名第五（產品集中在 PC／手機，eSSD 較少）；武漢第三座廠年底投產、明年全產。IPO 消息互相矛盾：Herald（8 月）報導估值目標 1 兆人民幣，DigitalToday（11 月）稱母公司已暫停 330 億人民幣的 IPO 計畫。**影響評估**：YMTC 主要衝擊消費級 NAND，對 SNDK（消費＋企業級）與 Kioxia 壓力最大；MU 已大致退出手機 NAND，受影響較小。
- **AI Server／Data center capex**：Alphabet 2026 capex 上看 $2,050 億，2027 年更高；六大雲端業者 2027 年 capex 估約 $1.5 兆。DELL 逆勢上漲，反映系統端需求穩健。
- **AI accelerator 生態**：MRVL 表示 scale-up 網路全面轉向乙太網路，UAL 交換器市場消失；客製化 ASIC（AWS Trainium 等）持續放量。NVDA 面臨出口管制與中國客戶轉單風險。
- **晶圓代工／先進封裝**：TSMC 10 月營收年增 59.7%、HPC 占 68%、2 奈米開始貢獻；ASX 的先進封裝需求跟著 CoWoS 擴產。
- **總經**：10 年期殖利率 5% 以上、Fed 預期 12/9 升息，高本益比與高 beta 的 AI 股最受估值壓力；記憶體股本益比低，相對受益於「便宜」的定位，但仍受族群情緒拖累。

## 4. 新聞重要性分級

- **高重要性**
  - 輝達中國走私案傳票報導與司法部否認的矛盾說法；黃仁勳 12/3 參院公開作證（Reuters/Bloomberg）
  - MU CEO：長約延伸到 2031 年以後、2027~2028 年更緊、價格下限毛利率高於過去高峰（Yahoo/Stocktwits）
  - TrendForce：2027 年 HBM 平均售價 +122%，1Q27 NAND 合約價 −0~5%
- **中重要性**
  - MRVL FY28 營收目標上調至超過 $220 億，Lumentum 合併疑慮
  - Alphabet 自由現金流連兩季轉負、2027 年 capex 更高
  - SNDK 遭分析師降評（券商不明）
  - Fed 12/9 升息預期、10 年期殖利率 5% 以上
- **低重要性**
  - YMTC IPO 傳聞互相矛盾（舊聞整理）
  - Kioxia、ARM、ASX、DELL 無個股新消息

## 5. 需要持續追蹤的訊號（未來 1-2 週）

- **12/3（週四）**：黃仁勳參院銀行委員會公開作證；ISM 服務業（預估 54.6）、初領失業金；SNDK 管理層出席 UBS 大會；韓股、東京開盤反應。
- **12/4（週五）**：11 月非農（預估約 9 萬人、失業率 4.1%）。
- **12/8-9**：FOMC（Warsh 主席），市場預期升息 1 碼，留意是否升 2 碼。
- **12/9**：MU $350 億庫藏股最早可開始執行。
- **12 月上旬**：TSMC、日月光 11 月營收；TrendForce 12 月 DRAM／NAND 合約價；MRVL 財報後目標價調整。
- **12/17**：Micron FQ1 FY27 財報（指引營收 $615 億、EPS $38.15）。
- **其他**：司法部對輝達的正式說法、中國客戶轉單、YMTC 武漢三廠投產與 IPO、CXMT 擴產、大型雲端 2027 capex 指引。

## 6. 前瞻觀點與分析師綜合看法

### (a) 多面向分析法綜合
1. **基本面**：DRAM／HBM 仍是供給偏緊，MU 的長約加上價格下限，讓 2027~2028 年的獲利下限變得更清楚。NAND 端則有供給成長 25~30% 與 2027 年跌價預測，SNDK、Kioxia 基本面的能見度低於 MU、SK Hynix。上游 AI capex（Alphabet、六大雲端 2027 年 $1.5 兆）仍在加速。
2. **估值面**：MU 前瞻本益比約 3.9 倍（Zacks），遠低於科技產業的 16 倍；SNDK 本益比也是個位數。NVDA 約 17 倍、TSM 約 22 倍（追蹤）。市場用「循環高峰」的邏輯折價記憶體股，若長約與價格下限被市場接受，評價有重估空間。
3. **技術面與股價位階**：MU 守住 $700，三天反彈後的第一次回檔幅度不大，結構較健康；SNDK 第四次在 $94 附近受壓，盤後跌到 $88，$85 是關鍵支撐。NVDA 跌回 $152，三連漲成果吐回一半以上。整體仍是「空頭架構中的反彈」，需站上 50 日均線才能確認反轉。
4. **籌碼／資金面**：韓股外資單日買超逾 3 兆韓元；MU 12/9 起可執行庫藏股；美股晶片股則出現三連漲後的獲利了結。殖利率 5% 以上與 Fed 升息預期，對高 beta 資金是壓力。
5. **產業循環位置**：DRAM／HBM 處於「價格持續上漲、長約鎖量」階段，循環高峰可能延後到 2028 年；NAND 則接近「價格高峰」，2027 年進入下行的機率較高。這是 MU 與 SNDK 股價表現分歧的根本原因。

### (b) 分析師目標價與評級綜合
- **Micron**：UBS 買進，目標價 $1,100（11/25 從 $1,625 下修）；BNP Paribas Exane 中立，$775（11/24）；Zacks 評等 #3（持有），理由是基本面強但市場擔心 AI 回報。多方理由：長約、價格下限、HBM 售罄、本益比極低；空方理由：2028 年後跌價、capex 大增。
- **SanDisk**：12/2 遭分析師降評（MarketBeat 標題，券商未知）；Rosenblatt 買進 $300（分割前口徑）、Citi 買進 $262.50（分割調整）、Evercore ISI 優於大盤 $175（前期資料）。多方理由：資料中心 SSD 爆發、指引強；空方理由：NAND 2027 年跌價、YMTC 競爭。
- **TSMC**：平均目標價 $586.69，20 家買進／強力買進、1 家持有（24/7 Wall St.）。
- **Marvell**：TipRanks 共識強力買進，平均目標價約 $304（財報前資料，可能調整）。
- **Samsung／SK Hynix**：有研究機構偏好韓日記憶體股勝過美國同業，但提醒 2028 年後價格可能大跌；高盛先前下修 Samsung、SK Hynix 目標價，預期 2028 年記憶體價格全面下跌約 20%（BigGo 標題）。

### (c) 情境推演（未來 6-12 個月）
- **多頭（Bull）**：MU 12/17 財報優於指引，長約價格下限被市場認可；HBM4 量產順利，2027 年 HBM 價格如 TrendForce 預期大漲；Fed 升息一次後暫停。→ MU 重回 $900~1,100（接近 UBS 目標價），SK Hynix、Samsung 創新高；SNDK 回到 $120 以上。
- **基準（Base）**：DRAM／HBM 維持吃緊，NAND 1Q27 小跌；Fed 升息 1~2 次；輝達監管風險沒有擴大。→ 記憶體股區間震盪，MU 在 $650~850、SNDK 在 $75~105；MU 與 SNDK 表現持續分化。
- **空頭（Bear）**：輝達調查擴大或出口管制收緊、中國客戶轉單加速；雲端業者因自由現金流壓力下修 2027 capex；NAND 跌價提前、YMTC／CXMT 擴產超預期；Fed 連續升息。→ MU 回測 $550~600（11 月低點），SNDK 跌破 $70，費半再跌 15% 以上。

### (d) 關鍵前瞻催化劑時間軸
- **近期（1-2 週）**：黃仁勳參院作證（12/3）、非農（12/4）、FOMC（12/9）、MU 庫藏股開啟（12/9）、MU 財報（12/17）。
- **1-2 個月**：TrendForce 1Q27 合約價定案、CES（1 月初）、TSMC 4Q 法說（1 月中）、Samsung／SK Hynix 4Q 財報（1 月下旬）、大型雲端 2027 capex 指引（1 月底~2 月初）。
- **中期（3-12 個月）**：HBM4 放量、MU 愛達荷 ID1 與 Tongluo 投產（2027 年中）、YMTC 武漢三廠全產、美國出口管制與 NDAA 條文、2027 下半年 NAND 價格走勢。

以上為綜合市場與分析師公開觀點及情境推演，非投資建議，個股估值偏高請自行評估風險。

## 7. 結論

今天最重要的變化是 AI 晶片股在三連漲後，因輝達中國走私調查的傳票報導而回吐，費半跌 2.59%，但大盤幾乎持平，賣壓集中在半導體。記憶體股內部明顯分化：MU 有 CEO「2027~2028 年更緊、價格下限高於過去高峰毛利率」的說法支撐，只跌 1.65% 並守住 $700；SNDK 跌 4.05%、盤後再跌，反映 NAND 2027 年跌價與 YMTC 競爭的疑慮。短線最值得關注的是今晚黃仁勳參院公開作證，以及 MU 在 12/9 庫藏股開啟、12/17 財報前能否守住 $700。風險方面，需留意 Fed 12/9 升息、10 年期殖利率 5% 以上，以及雲端業者自由現金流轉負可能引發的 capex 疑慮。

### 來源連結

**收盤價與市場**
- [Yahoo Finance：MU 報價](https://finance.yahoo.com/quote/MU/)
- [Nasdaq：MU 報價與官方收盤](https://www.nasdaq.com/market-activity/stocks/mu)
- [StockAnalysis：MU 歷史價格](https://stockanalysis.com/stocks/mu/history/)、[SNDK 歷史價格](https://stockanalysis.com/stocks/sndk/history/)
- [Yahoo Finance AlphaCheck：輝達領跌晶片股（12/2）](https://finance.yahoo.com/markets/article/nvidia-leads-chip-stocks-lower-after-a-2-trillion-rebound-as-washington-scrutiny-builds-alphacheck-144328031.html)

**SNDK / MU / 記憶體**
- [Yahoo/Stocktwits：MU、SNDK、SKHY 12 月開局強勢，美光長約延伸到 2031 年（12/1）](https://finance.yahoo.com/markets/stocks/articles/mu-sndk-skhy-start-december-031037103.html)
- [Parameter：SNDK 跌 5%，輝達調查與 NAND 價格前景拖累（12/2）](https://parameter.io/sandisk-sndk-stock-drops-5-as-nvidia-probe-and-nand-price-outlook-weigh)
- [MarketBeat：SNDK 因分析師降評下跌 4%（12/2）](https://www.marketbeat.com/instant-alerts/price-sandisk-nasdaq-sndk-stock-price-down-4-on-analyst-downgrade-2026-12-02/)
- [24/7 Wall St.：SNDK 跌 5%、MU 跌 2%，司法部傳票衝擊 AI 晶片股（12/2）](https://247wallst.com/investing/2026/12/02/sandisk-falls-5-micron-dips-2-as-dojs-nvidia-subpoena-in-china-smuggling-probes-hits-ai-chip-stocks-seagate-slides-3/)
- [Zacks：美光三個月跌 24%，為何仍值得持有（12/2）](https://www.zacks.com/stock/news/3038664/micron-falls-24-in-three-months-why-investors-should-hold-mu-stock)
- [Finviz：美光 12/17 公布 FQ1 財報](https://finviz.com/news/425476/micron-technology-to-report-fiscal-first-quarter-results-on-december-17-2026)
- [Wisevoter：TrendForce 預估 HBM 價格明年漲 122%（12/1）](https://wisevoter.com/world/2026/12/01/hbm-prices-forecast-rise-122-percent-ai-demand)
- [24/7 Wall St.：SK Hynix 11 月下跌，分析師看記憶體漲價到 2028（12/1）](https://247wallst.com/investing/2026/12/01/sk-hynix-had-a-negative-november-but-one-analyst-sees-a-big-memory-price-rally-into-2028/)
- [BigGo：高盛下修 Samsung、SK Hynix 目標價](https://finance.biggo.com/news/cc39f504-e7dd-4f74-aa27-ea1a456f73a0)
- [FN News：外資買超逾 3 兆韓元，Samsung、SK Hynix 反彈（12/2）](https://en.fnnews.com/news/202612021944040015)
- [Seoul Economic Daily：KOSPI 站上 5,400（12/2）](https://en.sedaily.com/market/2026/12/02/kospi-tops-5400-as-chip-rally-lifts-samsung-sk-hynix)

**Kioxia / YMTC / CXMT**
- [XenoSpectrum：Kioxia 下季營收僅成長 0.8%（10/30）](https://xenospectrum.com/en/kioxia-guidance-yen-nand-price/)
- [DigitalToday：CXMT、YMTC 高速成長並超越 Kioxia（11/24）](https://www.digitaltoday.co.kr/en/view/129738/cxmt-ymtc-rapid-growth-overtakes-kioxia)
- [Herald Business：YMTC 超越 Kioxia 成為 NAND 第三（8/16）](https://mbiz.heraldcorp.com/article/10841922)

**NVDA / MRVL / TSM / 其他**
- [Bloomberg：Blanche 稱司法部未就晶片銷售調查輝達（12/2，標題）](https://www.bloomberg.com/news/articles/2026-12-02/doj-isn-t-investigating-nvidia-over-chip-sales-blanche-says)
- [24/7 Wall St.：輝達因司法部傳票跌 3%（12/2）](https://247wallst.com/investing/2026/12/02/nvidia-falls-3-as-doj-subpoenas-it-in-china-chip-smuggling-probes-intel-slips-3-despite-topping-a-5b-custom-chip-run-rate-amd-dips/)
- [Motley Fool：Marvell 財報三大重點（12/2）](https://www.fool.com/earnings/takeaways/2026/12/02/marvell-3-key-takeaways-for-long-term-investors/)
- [24/7 Wall St.：TSMC 目標價分析（12/2）](https://247wallst.com/investing/2026/12/02/tsmc-stock-my-price-target-after-its-51-revenue-growth/)
- [Gotrade：TSMC 12/1 上漲 3.5%](https://www.heygotrade.com/en/news/tsmc-tsm-stock-news-december-2-2026/)

**Mag 7 / 總經**
- [Motley Fool：AI 支出讓 Alphabet 自由現金流轉負（12/2）](https://fool.com/investing/2026/12/02/warning-ai-spending-push-alphabet-free-cash-flow-into-the-red)
- [Crypto Briefing：Alphabet 自由現金流 −$91 億](https://cryptobriefing.com/alphabet-reports-negative-91b-free-cash-flow-amid-ai-spending)
- [TraderFactor：ADP 前瞻、美元走強（12/2）](https://traderfactor.com/adp-jobs-dollar-firms-gold-slips-stocks-rally/)
- [Univest：本週美股總經與 12/8-9 FOMC 預期](https://univest.in/blogs/us-markets-week-ahead-30-november-4-december-2026-ism-adp-jobs-report-fed-8-9-december-hike-odds-ist-timings-india-impact)
- [ForexFactory：ISM 服務業 PMI 日曆](https://www.forexfactory.com/calendar/253-us-ism-services-pmi)
