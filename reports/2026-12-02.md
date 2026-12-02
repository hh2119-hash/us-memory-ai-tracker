# 美股記憶體 / AI 硬體 / Mag 7 追蹤報告
日期：2026-12-02
執行時間：台灣時間 08:00（涵蓋 12/1 美股交易日、盤後財報與 12/2 亞股盤前）

今日主要參考來源：Yahoo Finance（收盤價、盤後價、市場直播）、StockAnalysis（收盤價交叉驗證）、Benzinga、Motley Fool、TipRanks、Investing.com、Stock Titan、Unusual Whales（引述 AP、NYT、Bloomberg）、Seoul Economic Daily、Bloomberg（標題與摘要）、Counterpoint Research（經 Benzinga 轉載）。Reuters 網域搜尋今日被代理拒絕，WSJ、MarketWatch 查無可引用的新內容，只能用轉載；ForexFactory、FinancialJuice 本次查無可引用頁面，總經資訊以 Yahoo Finance 直播與 AP 轉載補充。
收盤價核對：MU $731.58（+5.96%）、SNDK $93.87（+4.50%）— Yahoo 與 StockAnalysis 一致（12/1 收盤）；儀表板 prices.json 美股仍停在 11/30（MU $690.46、SNDK $89.83），韓、日股已到 12/1。內建瀏覽器未登入 GitHub、無法按「Run workflow」重跑，詳見文末結語。

## 1. 今日重點摘要

- **記憶體反彈第三天，費半大漲 4.71%**：12/1（週二）MU +5.96% 收 $731.58，站上 $700 關卡（盤中高點 $738.30）；SNDK +4.50% 收 $93.87。費半收 9,883.19，AMD +8.4%、Broadcom +5.4%、SK Hynix ADR +5.1%（Seoul Economic Daily）。三天累計 MU 約 +21.7%（相對 11/25 的 $601.25），SNDK 約 +27%。
- **盤後轉弱：MRVL 財報優於預期，股價反而下跌**：MRVL 3Q FY27 營收 $31.55 億（年增 52%）、EPS $1.11，都小幅高於預期；4Q 營收指引 $39 億 ±5%，高於市場預估的 $37.3 億。但盤後跌到約 $146（約 −5%，Yahoo 盤後價）。盤後 MU 約 $723.5（−1.1%）、SNDK 約 $91.6（−2.4%），反彈動能暫時降溫。
- **NVDA：川普傳考慮讓美國政府入股，黃仁勳閉門作證**：NVDA +2.70% 收 $156.67，盤中最多 +4.9%。Semafor 報導川普提出政府入股構想（但尚未和公司接洽，Motley Fool）。黃仁勳在眾院外交委員會閉門作證，表示不認為 Alice Huang 是中國間諜，並承諾遵守出口管制。但 NYT 報導，在與她有關的中國公司發現含受管制晶片的輝達伺服器（Unusual Whales 引述）。週四（12/3）參院公開作證。
- **總經轉鷹：10 年期殖利率重回 5% 以上，油價大漲**：ISM 製造業維持擴張、10 月 JOLTS 職缺 770 萬，高於預期，10 年期殖利率上升 13bp，近兩週來首度站上 5%。美伊戰事可能再升溫，布蘭特原油漲逾 4% 至約 $91。市場普遍預期 Fed 下週（12/8-9）再升息；Apollo 首席經濟學家 Sløk 警告 Fed 正要犯下「歐洲 2011 年式」的錯誤（Yahoo Finance）。
- **大盤連三漲**：Nasdaq +1.31% 收 24,800.05，S&P 500 +0.81% 收 7,404.20，Dow +0.22%。S&P 500 自 10 月底以來首度連漲三天。科技 ETF XLK +2.3%，醫療類股 −1.4% 落後。
- **巴菲特辭世**：波克夏美東 12/1 收盤後宣布，巴菲特享壽 96 歲，接班人 Greg Abel 發表悼詞；BRK-B 當日 −0.94%（Yahoo Finance）。對科技股沒有直接基本面影響，但可能牽動今晚市場情緒與波克夏持股（如 AAPL）的討論。
- **韓股盤前續強，11 月出口年增 100.2%**：12/2 早上 8 點 Nextrade 盤前，Samsung 約 ₩197,200（+2.07%），接近 ₩200,000；SK Hynix 約 ₩1,300,000（+3.17%）（Seoul Economic Daily，盤前價）。韓國 11 月出口年增 100.2%，強化了晶片獲利的支撐。
- **NAND 市佔：SNDK 出貨占比升、營收占比降**：Counterpoint 3Q26 資料顯示 Samsung 拿下 24% 出貨、28% 營收；SK Hynix 21% 出貨、19% 營收。SNDK 出貨占比 +1 個百分點，但營收占比 −2 個百分點（Benzinga 引述），代表平均售價偏弱。
- **AI 資本支出新訊號**：OpenAI 今年現金消耗預估上修至約 $450 億（比原本多約 80%），2027 年營收預估約 $1,050 億（The Information，經 Yahoo 轉載）。AWS 推出 Trainium3SR 推論加速套件；Meta 開賣 $299 AI 裝置 Muse Charm。

## 2. 個股最新消息

### SNDK / SanDisk
- **最新消息**：連續第三天上漲；Counterpoint 3Q NAND 市佔資料顯示營收占比下滑。
- **股價**：12/1 收盤 $93.87（+4.50%），盤中區間 $85.26~$94.18，成交量約 1.37 億股。盤後約 $91.60（−2.4%，盤後價）。
- **重要新聞摘要**：Benzinga（12/1）把盤前漲勢歸因於輝達帶動的半導體反彈，以及 AI 資料中心對企業級 SSD 的需求。同篇引述 Counterpoint：3Q26 SNDK NAND 出貨占比 +1 個百分點，營收占比 −2 個百分點；Samsung 以 24% 出貨、28% 營收居首。Rosenblatt 維持買進，但目標價下修至 $300（分割前口徑，GuruFocus）。
- **解讀**：「出貨占比升、營收占比降」代表 SNDK 是用價格換量，NAND 均價仍有壓力，和 11 月以來 NAND 現貨走跌的方向一致。股價第三次挑戰 $94~$95 卻都沒有站上，這個區間的賣壓明顯。
- **對股價可能影響**：短線中性；盤後跟著 MRVL 轉弱，今晚可能先回測 $90。
- **觀察重點**：$95 壓力能否突破、TrendForce 12 月 NAND 合約價、YMTC 市佔變化。

### MU / Micron
- **最新消息**：連續第三天上漲，收盤站上 $700。
- **股價**：12/1 收盤 $731.58（+5.96%），盤中區間 $686.64~$738.30，成交量約 3,680 萬股。盤後約 $723.51（−1.1%，盤後價）。
- **重要新聞摘要**：Benzinga（12/1）指出 MU 盤前漲近 4%，原因包括 AI 記憶體需求、韓國記憶體股上漲，以及華爾街看好供給吃緊延續到 2027~2028 年。CNBC《Final Trades》中 Bryn Talkington 認為 DRAM 族群「已反映很多負面情緒」。另有報導提到 MU 的 $350 億庫藏股窗口即將開啟（Blockonomi），以及 11 月整月下跌約 22%、買回受限的說法（WiseVoter）。
- **解讀**：站上 $700 是技術面轉強的第一個訊號，三天反彈約 22%，已收復 11 月跌幅的大半。財報前的靜默期限制會在財報後解除，屆時庫藏股可能成為籌碼支撐。
- **對股價可能影響**：中性偏多；$700 由壓力轉為支撐，回測不破才算有效突破。
- **觀察重點**：12/17 FQ1 FY27 財報、HBM4 合約與 2027 年定價、Fed 升息對高 beta 股的影響。

### DELL / Dell
- **最新消息**：今日暫無重大個股新聞，股價跟著 AI 硬體族群大漲。
- **股價**：12/1 收盤 $353.01（+7.49%），兩天累計 +11.4%。
- **重要新聞摘要**：AI 伺服器與晶片族群全面走強；同日 Cerebras +17.3%（宣布與輝達合作）、Bloom Energy +18.1%（SpaceX AI 資料中心可能採用其燃料電池），AI 基礎建設族群資金回流（Unusual Whales）。
- **解讀**：財報後超跌的修正持續；記憶體成本上漲對伺服器毛利的壓力仍在，但市場目前更在意 AI 伺服器訂單。
- **對股價可能影響**：中性偏多，短線漲多後波動放大。
- **觀察重點**：東南亞出貨恢復時程、記憶體成本轉嫁、OpenAI 等客戶的資本支出。

### ARM / Arm
- **最新消息**：今日暫無重大更新。
- **股價**：12/1 收盤 $179.48（+4.76%）。
- **重要新聞摘要**：沒有個別新聞，跟著費半反彈；AWS 推出 Trainium3SR（自研晶片陣營擴大，長期對 Arm 架構授權有利）。
- **解讀**：前一天落後，這次補漲，屬於族群輪動。
- **對股價可能影響**：隨大盤波動。
- **觀察重點**：FOMC、軟銀動向、雲端自研 CPU/加速器的出貨。

### MRVL / Marvell
- **最新消息**：3Q FY27 財報（12/1 盤後）營收、EPS 與 4Q 指引都優於預期，但股價盤後下跌。
- **股價**：12/1 收盤 $153.67（+6.03%）；盤後約 $145.99（約 −5.0%，盤後價）。
- **重要新聞摘要**：營收 $31.55 億，創新高（年增 52%）；EPS $1.11（預期 $1.10）；資料中心營收年增 75%；調整後毛利率 58.4%；營業現金流創新高，達 $7.755 億。4Q 指引：營收 $39 億 ±5%（預期 $37.3 億）、毛利率 59~60%、EPS $1.47 ±$0.09（預期 $1.36）。執行長 Matt Murphy 表示 AI 訂單「異常強勁」，4Q 資料中心營收將年增一倍以上。Lumentum 併購案：合併後 FY2031 EPS 目標由獨立的 $30 以上提高到 $35 以上，預計 2027 年底前完成（TipRanks、Investing.com）。
- **解讀**：數字本身很強，盤後下跌主要有三個原因：一是財報前兩天已漲約 9%，漲多後獲利了結；二是 Futu 引述部分分析師認為 4Q 指引未達最樂觀預期；三是市場對 Lumentum 全股票併購的稀釋與整合風險仍有疑慮。
- **對股價可能影響**：短線偏空（盤後 −5%），中期基本面偏多。
- **觀察重點**：今晚正式交易的跌幅能否收斂、分析師目標價調整（TipRanks 平均 $304 仍待更新）、Lumentum 審批進度。

### NVDA / NVIDIA
- **最新消息**：黃仁勳在眾院閉門作證；傳川普考慮讓政府入股；宣布與 SpaceX、Cerebras、Infleqtion 合作。
- **股價**：12/1 收盤 $156.67（+2.70%），盤中區間 $155.57~$159.98，成交量 2.32 億股，高於均量。盤後約 $156.41（−0.17%）。
- **重要新聞摘要**：黃仁勳在書面證詞中表示，不認為前 Megaspeed 高管 Alice Huang 是中國情報人員，並承諾遵守出口管制。兩黨議員都表示需要更多細節，外交委員會主席 Mast 要求「全面損害評估」。NYT 報導，在與 Alice Huang 有關的中國公司發現含受管制晶片的輝達伺服器。Semafor 報導川普提出政府入股構想（Motley Fool）。合作方面涵蓋軌道資料中心（SpaceX）、AI 推論（Cerebras）與量子運算（Infleqtion）。
- **解讀**：政府入股的傳聞有兩面：短線被解讀為「政治背書」而上漲，但也可能帶來治理與出口政策干預的不確定性。股價距高點仍約 −34%，本益比約 17 倍（Motley Fool）。
- **對股價可能影響**：高波動；週四公開作證是最大的事件風險。
- **觀察重點**：12/2 法務長 Tim Teter 受訪、12/3 參院公開作證、政府入股細節、NDAA 出口管制條文。

### TSM / TSMC
- **最新消息**：今日暫無重大個股更新。
- **股價**：12/1 收盤 $378.32（+3.54%）。
- **重要新聞摘要**：跟著費半與 AI 晶片族群上漲。
- **解讀**：AMD、Broadcom、MRVL 等客戶的 AI 訂單動能延續，對先進製程與 CoWoS 需求是正面訊號。
- **對股價可能影響**：中性偏多。
- **觀察重點**：12/10 前後公布 11 月營收、CoWoS 擴產與 2027 年報價。

### ASX / ASE Technology
- **最新消息**：今日暫無重大個股更新。
- **股價**：12/1 收盤 $35.33（+6.19%），連續三個交易日上漲（11/27 收 $31.34 → 12/1 收 $35.33，+12.7%）。
- **重要新聞摘要**：沒有個別新聞，屬於高 beta 的補漲。
- **解讀**：先進封裝需求加上超跌，連續大幅反彈，短線已偏熱。
- **對股價可能影響**：隨類股波動。
- **觀察重點**：日月光 11 月營收、CoWoS 外包訂單。

### Kioxia（285A.T）
- **最新消息**：今日暫無重大更新。
- **股價**：12/1 收盤 ¥9,480（−0.17%），三天大漲後漲勢暫停。
- **重要新聞摘要**：Counterpoint 3Q NAND 市佔資料公布（Benzinga 轉載）；SNDK「出貨升、營收降」的結構，也反映合資夥伴 Kioxia 面臨的 NAND 均價壓力。
- **解讀**：從 ¥6,895 反彈到約 ¥9,500 後開始整理，美股盤後 SNDK 轉弱，今天可能跟著震盪。
- **對股價可能影響**：短線高檔震盪。
- **觀察重點**：NAND 合約價、與 SNDK 合資廠的投資節奏、YMTC 市佔。

### Samsung Electronics（005930.KS）
- **最新消息**：盤前接近 ₩200,000；Counterpoint 3Q NAND 營收市佔 28%，排名第一。
- **股價**：12/1 收盤 ₩193,200（+0.78%）；12/2 Nextrade 盤前約 ₩197,200（+2.07%，盤前價）。
- **重要新聞摘要**：韓國 11 月出口年增 100.2%；外資回補、KOSPI 可望連漲第五天（Seoul Economic Daily）。Herald Business 指出，外資今年以來在 Samsung、SK Hynix 合計賣超近 200 兆韓元。
- **解讀**：出口數據支撐獲利預期；突破 ₩200,000 是重要的心理關卡。
- **對股價可能影響**：偏多。
- **觀察重點**：₩200,000 關卡、外資動向、HBM4 對輝達的供貨。

### SK Hynix（000660.KS）
- **最新消息**：美股 ADR（SKHY）+5.1%，韓股盤前上漲約 3%。
- **股價**：12/1 收盤 ₩1,260,000（+1.86%）；12/2 Nextrade 盤前約 ₩1,300,000（+3.17%，盤前價）；SKHY 12/1 收 $133.98。
- **重要新聞摘要**：每日約 70 萬股的庫藏股買回持續（執行至 2027/1/28）；Counterpoint 3Q NAND 出貨占比 21%、營收占比 19%。
- **解讀**：HBM 曝險最高，加上公司買回，是記憶體族群中籌碼面最強的一檔。
- **對股價可能影響**：偏多。
- **觀察重點**：₩1,300,000 能否站穩、HBM4 定價與 2027 合約、Rubin 的 HBM 配置。

## 2-A. Mag 7 科技巨頭追蹤（AAPL／MSFT／GOOGL／AMZN／META／NVDA／TSLA）

| 公司代號 | 近期動態 | 股價（12/1 收盤，參考值） | 解讀 |
|---|---|---|---|
| AAPL | 沒有重大新聞；巴菲特辭世，波克夏為主要股東之一 | $351.19（−0.79%） | 資金從防禦型權值股轉向 AI 硬體，連兩天下跌 |
| MSFT | 沒有新的個別消息，連三天下跌 | $475.46（−2.41%） | 七雄中最弱；市場對資本支出與 AI 變現落差的疑慮仍在 |
| GOOGL | 延續前一天 +7.35% 的漲勢 | $299.98（+1.63%） | 接近 $300 關卡，TPU 與 Gemini 題材是七雄中的強勢股 |
| AMZN | AWS re:Invent 推出 Trainium3SR 推論加速套件 | $262.48（+1.45%） | 自研晶片與 NVDA、Cerebras 競爭；有利 MRVL（AWS ASIC 夥伴）與 HBM 需求 |
| META | 在美國開賣 $299 AI 裝置 Muse Charm，比 OpenAI 硬體提早上市 | $647.97（+2.29%） | 消費端 AI 硬體的布局，對記憶體需求的直接影響有限 |
| NVDA | 黃仁勳閉門作證、傳政府入股、新合作 | $156.67（+2.70%） | 帶動整個 AI 硬體族群；政治風險與背書並存 |
| TSLA | 延續先前 SpaceX 合併傳聞與 CLSA 升評 | $424.46（+2.59%） | SpaceX 的 AI 資料中心布局（Bloom Energy 燃料電池）是新題材 |

**Mag 7 共同觀察**：七雄分化明顯。AI 硬體（NVDA）與 AI 平台（GOOGL、AMZN、META）上漲，軟體與防禦型權值股（MSFT、AAPL）走弱。對記憶體清單來說，最重要的上游訊號是 AWS 擴大自研推論晶片，以及 OpenAI 上修 2026 年現金消耗：AI 運算支出仍在加速，HBM 與企業級 SSD 的需求基礎還在。但 10 年期殖利率重回 5% 以上，對高估值科技股的評價是壓力。（價格為 12/1 收盤參考值，個股收盤總覽以儀表板網頁為準。）

## 3. 產業共同趨勢

- **DRAM / HBM**：華爾街看好供給吃緊延續到 2027~2028 年（Benzinga）；先前 KB 證券的「HBM 占 DRAM 產能由 22% 升至 32%」論點仍是多方主軸。韓國 11 月出口年增 100.2%，顯示記憶體出貨量與價格仍強。
- **NAND Flash**：Counterpoint 3Q26：Samsung 出貨 24%、營收 28%；SK Hynix 出貨 21%、營收 19%；SNDK 出貨占比 +1 個百分點、營收占比 −2 個百分點。NAND 的價格壓力比 DRAM 大。
- **YMTC / 長江存儲（中國競爭變數）**：今日沒有新消息。先前報導指出，YMTC 已首度擠進全球 NAND 出貨前三（Tom's Hardware、TweakTown），並在美國制裁下推進武漢第三座晶圓廠，IPO 輔導已通過審查（China Daily）。這是 SNDK、Kioxia「出貨升、均價降」的重要背景：中國低價產能擴大，壓低消費級 NAND 價格。MU 的 NAND 比重較低，受到的影響最小。CXMT（長鑫存儲）在 DRAM 端的擴產，同樣是 2027 年後通用 DRAM 價格的變數（Bloomberg 評論）。
- **AI Server / Data center capex**：OpenAI 2026 年現金消耗預估上修到約 $450 億、2027 年營收預估約 $1,050 億；AWS 推出 Trainium3SR；SpaceX 計畫在 Starbase 興建 AI 資料中心。AI 資本支出沒有放緩跡象。
- **AI accelerator 生態**：輝達與 Cerebras 合作做推論加速；AWS 自研晶片擴大；MRVL 資料中心營收年增 75%、4Q 將年增一倍以上，客製化 ASIC 與光通訊（Lumentum）需求強勁。Credo 盤後 −6.9%，顯示市場對 AI 網通股的財報要求很高。
- **晶圓代工 / 先進封裝**：TSM +3.54%、ASX +6.19%；AMD +8.4%、Broadcom +5.4%，客戶端動能有利於 CoWoS 需求。
- **PC / Server demand**：Dell 大漲 7.49%，但記憶體成本上漲對 PC 與一般伺服器出貨的壓力仍在，這部分今日沒有新數據。
- **總經**：10 年期殖利率 >5%、布蘭特原油約 $91（美伊戰事風險）、Fed 下週可望升息。這是壓抑高 beta 半導體股評價的主要外部因素。

## 4. 新聞重要性分級

- **高重要性**：
  - MRVL 財報優於預期但盤後下跌約 5%，影響今晚 AI 網通與 ASIC 族群情緒。
  - 黃仁勳閉門作證、川普傳考慮政府入股、NYT 報導受管制晶片流入中國，攸關 NVDA 治理與出口管制。
  - 10 年期殖利率站回 5% 以上、油價大漲，市場預期 Fed 12/9 升息。
  - 記憶體反彈第三天，MU 站上 $700，費半 +4.71%。
- **中重要性**：
  - Counterpoint 3Q NAND 市佔：SNDK 營收占比下滑。
  - 韓國 11 月出口年增 100.2%，Samsung、SK Hynix 盤前上漲。
  - OpenAI 上修現金消耗與營收預估；AWS 推出 Trainium3SR。
  - 巴菲特辭世（情緒面）。
- **低重要性**：
  - Meta 開賣 Muse Charm；Okta、MongoDB、Credo 盤後下跌。
  - ARM、TSM、ASX、DELL 今日沒有個別新聞，只隨族群波動。

## 5. 需要持續追蹤的訊號（未來 1-2 週）

- **12/2（週三）**：MRVL 財報後第一個交易日的表現；輝達法務長 Tim Teter 受訪；ADP 就業、ISM 服務業；韓股 Samsung 能否站上 ₩200,000。
- **12/3（週四）**：黃仁勳參院公開作證。
- **12/4（週五）**：11 月非農（預估約 8.5~9 萬、失業率 4.1%）。
- **12 月上旬**：TSMC、日月光 11 月營收；TrendForce 12 月合約價與每週現貨價；韓國穩定基金實際進場時點。
- **12/8-9**：FOMC（Warsh 主席），市場預期升息。
- **12/17**：Micron FQ1 FY27 財報，財報後庫藏股窗口開啟。
- **其他**：川普政府入股輝達的後續、NDAA 出口管制條文、YMTC/CXMT 擴產與 IPO、MRVL 目標價調整、大型雲端 2027 capex。

## 6. 前瞻觀點與分析師綜合看法

### (a) 多面向分析法綜合
1. **基本面**：DRAM/HBM 偏緊的格局沒有改變。韓國出口翻倍、MRVL 資料中心營收倍增、OpenAI 支出上修，都說明 AI 需求仍在加速。NAND 端則有「出貨升、均價降」的警訊，SNDK、Kioxia 的基本面仍弱於 MU、SK Hynix。
2. **估值面**：MU、SNDK 本益比仍在個位數，NVDA 約 17 倍。經過三天反彈，MU 約比 6 月高點低 40%、SNDK 約低 68%。市場仍用 2027~2028 年跌價情境折價，評價還沒有回到循環高峰水準。
3. **技術面**：MU 收盤站上 $700，是第一個轉強訊號，但盤後回落到約 $723，需要觀察 $700 能否守住。SNDK 第三次在 $94~$95 受壓。兩者仍在「空頭架構中的強彈」，要站上 50 日均線才算趨勢反轉。
4. **籌碼/資金面**：韓國外資回補、SK Hynix 加碼買回、MU 財報後可望開啟庫藏股窗口，都是支撐。殖利率重回 5% 以上、Fed 升息預期，則可能讓系統性資金減碼高 beta 股。
5. **產業循環位置**：仍在「價格高峰後、獲利高峰前」。這次反彈是在修正市場對 2027 年需求的過度悲觀；能否走成趨勢，要看 12 月合約價與 MU 12/17 財報。

### (b) 分析師目標價與評級綜合
- **Micron**：UBS 買進，目標價 $1,625→$1,100（11/25）；BNP Paribas Exane 中立，$1,700→$775（11/24）。現價 $731.58 已接近 BNP 的目標價，距 UBS 目標仍有約 50% 空間。
- **SanDisk**：Rosenblatt 維持買進，目標價下修至 $300（分割前口徑，GuruFocus）；Citi 買進，目標價 $262.50（分割調整）；Evercore ISI 優於大盤，$175；TipRanks 平均約 $252。
- **Marvell**：TipRanks 共識為強力買進（23 買進、5 持有、0 賣出），平均目標價約 $304，財報後預期會有調整。
- **NVIDIA**：S&P 負向觀察（信用面）；Motley Fool 認為 17 倍本益比偏低，但治理與政策風險未解。
- **Samsung / SK Hynix**：KB 證券看好記憶體循環延長。
（多方理由：AI 支出加速、HBM 排擠效應、長約鎖量、公司買回。空方理由：NAND 均價下滑、中國供給擴張、高利率、輝達治理與出口管制風險。）

### (c) 情境推演（未來 6-12 個月）
- **多頭（Bull）**：黃仁勳聽證平安落幕、政府入股被視為政策背書、12 月合約價優於預期、MU 12/17 財報上修指引。MU 挑戰 $800~$900，SNDK 突破 $95 後回到 $110~$140。
- **基準（Base）**：DRAM 漲幅收斂、NAND 溫和跌價、Fed 升息一次後觀望。記憶體股在 11 月低點與目前價位之間震盪：MU 約 $620~$780、SNDK 約 $78~$100。
- **空頭（Bear）**：聽證引發更嚴格的出口管制或輝達治理危機擴大、殖利率續升到 5.2% 以上、油價因美伊戰事飆升、NAND 合約價跌幅擴大。反彈失敗，MU 回測 $600 以下，SNDK 跌回 $75 以下。

### (d) 關鍵前瞻催化劑時間軸
- **近期（1-2 週）**：12/2 MRVL 財報後股價反應；12/3 黃仁勳公開作證；12/4 非農；12/9 FOMC；TrendForce 週報與 12 月合約價。
- **1-2 個月**：12/17 MU 財報；輝達政府入股與 S&P 評等；1 月 CES；1 月底起大型雲端財報與 2027 capex 指引。
- **中期（3-6 個月）**：HBM4 量產與 Rubin 出貨；YMTC IPO 與擴產；NDAA 出口管制條文；MRVL–Lumentum 併購審批；2027 年中供需是否轉向平衡。

以上為綜合市場與分析師公開觀點及情境推演，非投資建議，個股估值偏高請自行評估風險。

## 7. 結論

記憶體與 AI 硬體反彈延續到第三天：MU +5.96% 收 $731.58，站上 $700；SNDK +4.50% 收 $93.87；費半 +4.71%。驅動力是輝達利多（政府入股傳聞、聽證平安）與韓國出口翻倍。但盤後 MRVL 財報優於預期卻下跌約 5%，MU、SNDK 盤後也小幅回落，顯示連漲三天後追價意願降溫。短線最值得關注的是 MU 能否守住 $700、MRVL 今晚的實際跌幅，以及週四黃仁勳公開作證。風險方面，10 年期殖利率重回 5% 以上、油價因美伊戰事大漲、Fed 下週可能升息，加上 NAND 均價下滑（SNDK 營收市佔下降），反彈後回測的機率不低。

### 來源連結

- 收盤價：[Yahoo Finance MU](https://finance.yahoo.com/quote/MU/)、[StockAnalysis MU 歷史價格](https://stockanalysis.com/stocks/mu/history/)、[StockAnalysis SNDK 歷史價格](https://stockanalysis.com/stocks/sndk/history/)
- 大盤／總經：[Yahoo Finance 市場直播（12/1，含巴菲特辭世、殖利率、OpenAI、AWS、Meta）](https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-rise-as-ai-trade-rebounds-jensen-huang-testifies-in-dc-194654792.html)、[Unusual Whales 收盤綜述（12/1）](https://unusualwhales.com/news/stock-market-close-nvidia-chip-rebound-third-day-2026-12-01)、[Bloomberg 市場直播（12/2）](https://bloomberg.com/news/articles/2026-12-01/stock-market-today-dow-s-p-live-updates)、[Stock Titan 市場直播（12/1）](https://stocktitan.net/articles/stock-market-today-live-december-1-2026)
- SNDK：[Benzinga（12/1，含 Counterpoint NAND 市佔）](https://www.benzinga.com/markets/tech/26/12/63740483/whats-going-on-with-sandisk-stock-tuesday-6)、[GuruFocus：Rosenblatt 目標價下修](https://www.gurufocus.com/news/9232247/sndk-maintained-buy-by-rosenblatt-price-target-cut-to-300)、[Trefis（12/1）](https://www.trefis.com/stock/sndk/articles/630195/what-is-behind-the-move-in-sandisk-stock-2/2026-12-01)
- MU：[Benzinga（12/1）](https://www.benzinga.com/markets/tech/26/12/63738532/micron-stock-surges-again-tuesday-whats-going-on)、[Blockonomi：$350 億庫藏股](https://blockonomi.com/micron-mu-stock-gains-2-14-as-35-billion-buyback-window-approaches)、[WiseVoter：11 月跌 22%](https://wisevoter.com/world/2026/12/01/micron-shares-fall-november-buyback-limits)、[StockAnalysis MU 預測](https://stockanalysis.com/stocks/mu/forecast/)
- MRVL：[TipRanks（12/1）](https://www.tipranks.com/news/marvell-stock-slips-after-topping-q3-estimates-and-guidance)、[Investing.com 法說逐字稿](https://www.investing.com/news/transcripts/earnings-call-transcript-marvell-beats-q3-2026-estimates-but-shares-fall-after-hours-93CH-5059943)、[Investing.com 簡報重點](https://www.investing.com/news/company-news/marvell-q3-fy2027-slides-ai-surge-drives-52-revenue-jump-shares-dip-93CH-5059954)、[Marvell IR 財報新聞稿](https://investor.marvell.com/_assets/_ac63ce90d1ff746d1c2ef175708539b7/marvell/news/2026-12-01_Marvell_Technology_Inc_Reports_Third_Quarter_of_1045.pdf)、[Stock Titan](https://www.stocktitan.net/news/MRVL/marvell-technology-inc-reports-third-quarter-of-fiscal-year-2027-9o6kbipupdb3.html)、[Futu 牛牛](https://news.futunn.com/en/post/1006162170/marvell-technology-reported-record-q3-revenue-with-its-data-center)
- NVDA：[Motley Fool（12/1）](https://fool.com/investing/2026/12/01/why-nvidia-stock-jumped-today)、[Axios：黃仁勳作證日程](https://axios.com/2026/11/17/nvidia-jensen-huang-congress-testify-dates)、[Bloomberg Government](https://news.bgov.com/bloomberg-government-news/nvidias-huang-to-brief-congress-on-affair-after-subpoena-threat)
- 韓股：[Seoul Economic Daily（12/2 盤前）](https://en.sedaily.com/market/2026/12/02/samsung-sk-hynix-rise-2-3-percent-premarket-on-us-ai-chip)、[Herald Business：外資賣超](https://mbiz.heraldcorp.com/article/10950014)、[TradingKey 日韓股收盤](https://www.tradingkey.com/analysis/stocks/more/262329038-japan-south-korea-stocks-kospi-nikkei-softbank-sk-hynix-samsung-kioxia-tradingkey)
- YMTC／CXMT：[Tom's Hardware：YMTC 進入 NAND 前三](https://tomshardware.com/tech-industry/ymtc-breaks-into-the-top-three-nand-makers-for-the-first-time)、[Tom's Hardware：武漢第三廠](https://www.tomshardware.com/tech-industry/semiconductors/ymtc-moves-ahead-with-third-fab-in-wuhan-despite-us-sanctions)、[China Daily（上交所）：IPO 輔導](https://english.sse.com.cn/news/newsrelease/voice/c/c_20260821_10829630.shtml)、[Bloomberg Opinion：CXMT](https://www.bloomberg.com/opinion/articles/2026-07-15/china-s-cxmt-is-coming-to-crash-the-memory-chip-party)
- 產業：[Bloomberg：AI 記憶體短缺專題](https://www.bloomberg.com/graphics/2026-ai-boom-memory-chip-shortage/)、[Bloomberg Opinion：記憶體獲利循環](https://www.bloomberg.com/opinion/articles/2026-07-09/sk-hynix-micron-samsung-massive-chip-profits-are-a-guarantee-of-trouble)
