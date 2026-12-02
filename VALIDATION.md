# 筆記驗證紀錄

本檔保留分批驗證紀錄：第 1–5 節為 2026-11-19 的 P1–P62 批次；第 6 節起為 2026-11-20 的 P63–P117 批次。舊表的「當次未展開／未 push」是歷史狀態，不能取代後續紀錄。**撰寫完成、本機驗證、線上雙平台驗收是三個不同狀態。**

## 1. 教材與內容核對

| 項目 | 結果與界線 |
| --- | --- |
| PDF 身份與頁數 | 合併講義 270 頁；原文書 685 頁，題名頁 4.03x。版本內部差異與 SHA-256 見 [教材紀錄](reference/README.md) |
| 頁序 | P18／P41／P63 章節封面符合本次範圍；所有十章起點與結尾完成結構核對 |
| 本次教材閱讀 | 已抽取並讀取 P1–P63 文字；P63 僅確認下一章封面 |
| 原圖人工核對 | 已渲染並檢視 P24、P26、P30、P33、P36、P37、P38、P40、P59、P60，確認箭頭方向與數值 |
| 來源差異 | 保留 Week 1／Week 2、Phase 3、P60 原例與補充案例的差別；課程政策保留 P15 暫定性 |
| 不在本次範圍的 PDF 異常 | P145、P205、P207、P208 遺失 XObject resource 警告已記錄；未修復原始教材 |
| 技術條件 | 已對照原始論文補足 FIFO、FLP、持久 Promise／Accepted、Adoption、Raft 日誌新舊與 currentTerm 提交條件 |

## 2. 可執行算例核算

在 Repository 根目錄執行：

```text
python tools/verify-examples.py
```

本次實際輸出：

```text
PASS: P24/P26 timestamps and 225 event-pair causality checks
PASS: P33 conservation; 27 checkpoint combinations; R-Graph; domino trace
PASS: quorum intersections; adoption; Raft freshness and old-term counterexample
All finite example checks passed; this is not a full protocol proof.
```

時鐘比較另以事件祖先集合核對向量關係；checkpoint 組合以逐訊息 send／receive 是否包含核對。共識部分檢查有限 quorum 與選值、選票案例，**不是** 完整協定實作、全訊息排程探索或形式證明。

## 3. Markdown 與 Mermaid 本機驗證

使用 markdown-it 解析 Markdown，並在 headless Microsoft Edge 中載入 Mermaid，實際渲染三篇筆記的圖表。工具套件與預覽圖保存在系統暫存目錄，未加入 Repository。

| 項目 | 結果 |
| --- | --- |
| UTF-8 內容 | 已重新讀取所有 Markdown；沒有 Unicode replacement character 或連續問號損毀。先前 PowerShell 管線造成的問號內容已重建 |
| 三章內容 | Chapter 00／01／02 共 21 題英文單選題，每題包含 A–D 解析 |
| Mermaid | 共 9 圖；全部完成解析與 SVG 渲染，並逐張檢視生成圖 |
| Markdown 表格 | 最終解析 9 份 Markdown，共 43 張表；三章渲染後未發現欄數不一致 |
| 程式碼區塊 | 未發現未關閉 fence；Mermaid 使用 flowchart、sequenceDiagram、stateDiagram-v2 的基本語法 |
| 章節連結 | 16 個本機 Markdown 檔案連結通過存在性檢查；HackMD Note URL 均保持待連結 |
| 公式 | 採 Unicode／行內程式碼的文字表達，如 `q = ⌊N/2⌋ + 1`，無需平台專屬數學渲染 |
| 圖片 URL | 沒有新增 Markdown 圖片；圖片來源／授權檢查不適用。所有技術圖為內嵌原創 Mermaid |
| 桌面預覽 | 1280px 視窗，三篇無頁面水平溢出；沒有 browser pageerror |
| 窄螢幕預覽 | 390px 下 Chapter 00 無水平溢出；Chapter 01／02 的寬表最小寬度約 528／565px，需平台提供水平捲動，仍保留發布後檢查項目 |

這是本機 CommonMark／GFM 相容語法與 Mermaid 預覽，沒有複製 GitHub 或 HackMD 的實際渲染器、CSS 或 Mermaid 版本。窄螢幕表格的水平捲動必須在目標平台另驗，不縮小圖中文字來冒充可讀。

已修正中文術語後接正文時，CommonMark 對粗體結尾標點的解析問題。寬時序圖在手機預覽會隨可用寬度縮放；文字推演與狀態表保留完整內容，發布後仍需確認平台能水平捲動或放大閱讀圖表。

## 4. 外部來源與 Git 保護

正文採用的 Lamport 時鐘、Snapshot、Paxos、Part-Time Parliament、FLP、Netzer–Xu、Raft、原文書作者頁、etcd 與 ZooKeeper 官方連結，已實際讀取；最初 Microsoft Research 的 Part-Time Parliament 路徑回傳 404，已改成作者提供的 PDF。

Dynamo 論文與 Flink 2.1 官方資料另作 Chapter 01 的實際應用補充，明確區分原始協定與產品設計。來源清單與查詢日期列於章末，不使用外部圖片。

提交前檢查 `git diff --check` 與 staged diff；只選取本次筆記、規範、索引與算例程式。使用 `git check-ignore` 確認兩份 `reference/*.pdf` 被忽略；PDF 留在本機，不列入提交。

## 5. 尚未執行的驗收

| 項目 | 狀態 | 待完成條件 |
| --- | --- | --- |
| GitHub 實際文件顯示 | NOT_RUN | 本次尚未 push；發布後檢查表格、Mermaid、文字公式與章節導覽 |
| HackMD 實際 Note 顯示 | NOT_RUN | 尚無 Note URL；從已發布 GitHub 檔案逐篇 Pull，確認兩平台內容一致 |
| 外部圖片／raw URL | 不適用 | 本次沒有圖片資產；未來新增時先提交 GitHub 再驗證顯示 |
| 真實叢集故障注入／效能 | NOT_RUN | 本次為學習筆記與有限算例；未部署 Paxos、Raft、Flink 或 checkpoint 服務 |
| P63 起完整筆記 | 未展開 | 下一次從 ZooKeeper 封面與對應教材重新閱讀 |

此紀錄不代表已完成線上雙平台驗收，也不代表原始協定的所有實作細節均已測試。

## 6. 2026-11-20：Chapter 03／04 的教材與技術核對

新增筆記為 `notes/03-zookeeper.md`（P63–P89）與 `notes/04-peer-to-peer-gossip.md`（P90–P117）。已重新讀取此 55 頁文字，並檢視 P67、P78、P84、P88、P103、P106、P107、P109、P110、P112、P116 的渲染圖。P118 只確認下一章封面，未展開內容。

核對重點包括四投票者的 quorum 基數、ZAB 與交易 2PC 的界線、Session／TCP、標準 Watch 與漏通知競爭、sync 語義限制、Gossip 單輪條件期望與近似、Chord successor／finger、CFS 原始唯讀語義與可變資料的共識延伸。差異逐項列在 [教材紀錄](reference/README.md)。

官方文件以 ZooKeeper 3.9.4 固定版本核對；新增七篇論文已下載至本機 `reference/`，檔頭、題名、頁數、可讀文字與 SHA-256 均已記錄。只引用實際閱讀的相關範圍，不宣稱已重現所有論文實驗與證明。

13 個新章節的唯一外部引用 URL 中，12 個以 Python HTTP GET 成功取得；Microsoft 的 Sybil PDF 對該 HTTP client 回傳 403，但已以 Windows Invoke-WebRequest 成功下載並核對原論文。沒有關閉 TLS 憑證驗證；Cornell 的 PDF 曾在 Python client 遇到憑證鏈問題，改用系統信任憑證的 Windows 下載方式後取得。這些差異不被隱藏為「所有工具皆可讀取」。

## 7. 2026-11-20：有限算例驗證

實際執行：

```text
python tools/verify-coordination-p2p.py
```

輸出：

```text
PASS: quorum count, CAS, 15 lock queues, predecessor races and fencing example
PASS: seven-row Gossip table, exact finite-round expectations, six-node dissemination
PASS: CAN split, area conservation and 400 coordinate ownership checks
PASS: Chord fingers, 384 lookups, wraparound, single join and transferred keys
Finite examples passed; no live cluster, full protocol proof or arbitrary churn test.
```

Gossip 除核對正文數值表，也枚舉 N=2–5 的單輪 partner 選擇，比對有限 N 的條件期望，沒有把隨機試跑的結果當成公式證明。Chord 對六個起點、全部 64 個 keys 驗證靜態 ring 的 owner，另核算 wraparound 與 N15 加入後需移交的 keys 11–15。CAN 用 400 個座標點檢查分裂後唯一 owner 與面積守恆，另測切分邊界。

ZooKeeper 部分驗證的是有限隊列、CAS 與前驅消失的教學交錯；不模擬真實 ZAB、網路、SDK、Session Expiration 或持久化。因此不將「算例通過」稱為分散式鎖實作已驗收。原 `python tools/verify-examples.py` 也已重跑，Chapter 01／02 的既有算例全部通過。

## 8. 2026-11-20：本機渲染與尚未完成的驗收

仍以 markdown-it 與 headless Microsoft Edge／Mermaid 檢查語法與本機預覽；所有新圖是內嵌原創 Mermaid，沒有新增公開 SVG／PNG 或外部圖片。

| 項目 | 本批結果 |
| --- | --- |
| 新增英文單選題 | ZooKeeper 8 題、P2P 9 題，共 17 題；每題均含 A–D 解析 |
| 新增 Mermaid | 9 圖（Chapter 03 四圖、Chapter 04 五圖），全部成功解析、渲染並逐張檢視 |
| 桌面預覽 | 1280px 下兩章無頁面水平溢出，表格欄數一致，沒有 browser pageerror |
| 手機預覽 | 390px 下 ZooKeeper 的部分表格最小寬度約 466px，需水平捲動；P2P 無頁面水平溢出，但寬時序圖仍須確認放大可讀性 |
| 文字與導覽 | UTF-8、fence、圖片 URL 規則與本機連結存在性檢查通過；章首保留標題並直接進正文 |
| GitHub 實際顯示 | 新增兩章 NOT_RUN；Chapter 00–02 曾於前批推送，但不能據此宣稱這次新章節已在線上驗收 |
| HackMD 實際顯示 | NOT_RUN；仍無 Note URL，需從 GitHub 已存在檔案 Pull，禁止空白 Note Push |
| 真實服務／網路故障注入 | NOT_RUN；未啟動 ZooKeeper、CAN、Chord、Gossip 或 Web3 部署 |
| 後續章節 | P118 起未展開；使用者閱讀完成狀態未自動前進 |

公開索引更新與 PDF 存檔分開；所有 `reference/*.pdf` 均留在本機。提交前另檢查 staged paths、diff 與忽略規則，避免將教材與下載論文納入 Git。

## 9. 2026-11-22 教學改版

從 `63deb0e` 的同步版本依 04、03、01、02、00 重構。每篇章末的對照表列出講義頁次、概念與原理、圖解與推演，以及轉往下一個主題的問題。核對合併講義 P1–P117 的文字與 19 張關鍵投影片，並依各章用到的範圍對照第 4 版原文書、MIT 課程及原始論文／官方文件。引文的頁碼均指各自 PDF 的實體頁碼。

| 章節 | 改版前的閱讀阻礙 | 改版後的教學路徑 |
| --- | --- | --- |
| 04，P90–P117 | Overlay 問答重複課文，搜尋、散布與定位混在比較表裡 | 從找同一份映像檔解釋每個 Logical Hop，再經多播、目錄、泛洪到 Gossip、CAN、Chord 與 CFS |
| 03，P63–P89 | 元件、API、名詞連續出現，鎖的規則先於可觀測行為 | 工作節點讀設定、ZAB 提交、版本競爭、成員通知、正常排隊，再看監看競爭、到期和外部寫入 |
| 01，P18–P40 | 先讀時鐘分類與 Snapshot 規格，才知道要找出什麼 | 從轉帳日誌進入因果，並排兩種時鐘的四條訊息，先算 50 元快照，再推導 Marker 規則與回復線 |
| 02，P41–P62 | 角色、狀態與完整規則堆在正常路徑前 | 從最後一席及逾時進入 Paxos 10/A，再解釋合法選值；Raft 先看任期 4、index 8，再看選舉限制與五節點反例 |
| 00，P1–P17 | 設計原理集中在抽象比較表，後續章節之間缺少問題銜接 | 用庫存 1→0 和 r1 重送建立提交、故障與去重的直覺，再連到各章機制 |

- 本機 Markdown／渲染通過。以 markdown-it 檢查 11 份 Markdown、34 個相對連結、51 張表格及圍欄。以 headless Microsoft Edge 渲染五章的 22 張 Mermaid 圖。在 1280 px 與 390 px 預覽無頁面水平溢出，長程式碼與文字圖可在各自區塊捲動。公式使用純文字或程式碼，並由算例程式核算。24 題英文單選均有 A–D 選項與逐項解析。
- `python tools/verify-examples.py` 與 `python tools/verify-coordination-p2p.py` 均通過。涵蓋時間戳、快照守恆、檢查點組合、多數相交、提案採用、Raft 新舊日誌、ZooKeeper 排隊競爭、Gossip 機率、CAN 區域及 Chord 路由。測試範圍是有限算例。
- GitHub 與 HackMD 的改版畫面均為 `NOT_RUN`。本次只提交本機版本。所有圖以內嵌 Mermaid 或文字呈現，沒有需要遠端載入的 SVG、PNG 或外部圖片。真實叢集部署、故障注入與效能量測同為 `NOT_RUN`。
- 確認本機教材及 15 份論文 PDF 均受忽略規則保護。P118 起維持待整理。

## 10. 2026-11-27：Chapter 05–09 (P118–P270) 完成整理與本機驗證

依課程講義 `reference/整包.pdf` P118–P270 與課堂標註考點完成剩餘五章筆記：

- `notes/05-consistency-replication-transactions.md`（P118–P155）：涵蓋 Sequential Consistency、ACID 之 Isolation、2PC 結合 OCC 驗證階段與完整一致性光譜及並行控制。
- `notes/06-leveldb-hbase.md`（P156–P182）：涵蓋 LSM-Tree 降低寫入放大、LevelDB Bloom Filter 無偽陰性、Compaction 與 HBase `.META.` 快取。
- `notes/07-hdfs-mapreduce-yarn-spark.md`（P183–P210）：涵蓋 HDFS NameNode 小檔案記憶體瓶頸、MapReduce、YARN/DRF/Hazard Rate 與 Spark RDD Lineage 容錯重算。
- `notes/08-kafka-stream-processing.md`（P211–P238）：涵蓋 Kafka 分區全序、ISR/`acks`、`sendfile()` Zero-Copy 與 Kafka Streams Changelog 狀態還原。
- `notes/09-blockchain-foundations.md`（P239–P270）：涵蓋 ECC、PoW 分叉與最長鏈原則、Smart Contract 被動觸發與確定性執行、Ledger vs World State。

### 本機實測結果

| 項目 | 結果與界線 |
| --- | --- |
| 教材與圖表核對 | 已用 PyMuPDF 抽取並閱讀 P118–P270 全部 153 頁文字；渲染檢視 P127、P134、P145、P150、P151、P170、P171、P177、P205、P207、P208、P230、P235、P257、P265 共 15 張關鍵圖與 XObject 警告頁，確認缺失 XObject 皆屬裝飾元素。 |
| 有限算例程式 | 執行 `python3 tools/verify-examples.py`、`python3 tools/verify-coordination-p2p.py` 與新增之 `python3 tools/verify-remaining-chapters.py` 皆 PASS（涵蓋 126 種交錯、Isolation 轉帳不變量、2PC+OCC 驗證、MVCC、WA=40.96x、Bloom Filter 無偽陰性與 0.82% 偽陽性率、K-Way Min-Heap、NameNode 131.4 GB/yr、DRF (3,2)、Exponential/Pareto DFR、RDD Lineage 局部重算、Kafka Consumer Group、Changelog 重播、Merkle Proof、PoW Nonce、最長鏈重組與被動合約檢查）。 |
| Markdown / LaTeX / 連結靜態檢查 | Python 腳本檢查 5 份新筆記與 2 份 README：UTF-8、半形標點、無標題 LaTeX、無 `\operatorname`、粗體與公式分離、公式配對與前後空行、19 張表格欄數一致、58 個相對連結存在、無未關閉圍欄，全部 0 錯誤。 |
| 練習題與圖解數量 | 新增 25 題英文單選題（每章 5 題，均附 A–D 解析）與 12 張內嵌原創 Mermaid 圖（已移除 `<br/>` HTML 標籤以提高雙平台相容性），每張圖皆附完整文字推演。 |
| 學習進度保護 | 保持使用者既有進度（P1–P62 已學習），Chapter 03–09 均標示為 `待閱讀/已整理`。 |

### GitHub 線上實際渲染驗證（2026-11-27／2026-11-29 教材級重構複驗）

推送至 `origin/main` 後，以無頭 Chrome（Playwright）實際載入公開 Repository 的線上頁面並滾動觸發完整渲染與截圖目檢：

| 項目 | 線上實測結果 |
| --- | --- |
| 教材級重構涵蓋範圍 | Chapter 02 補入 Learner 擴展唯讀副本與多數門檻數值算例；Chapter 05–09 全面重構為完整課本敘述（含講義驗證英文原文引言、正反例推演、八組嚴格概念區分、考點深度算例與 24 張內嵌 Mermaid 圖）。 |
| 頁面存取與表格 | `README.md`、`notes/README.md`、`notes/02`、`notes/05`–`09`、`VALIDATION.md` 全數回傳 HTTP 200，表格與跨章節導覽正常顯示。 |
| GitHub LaTeX 渲染 | 全數 `<math-renderer>` 元件（Ch02 42 處、Ch05 347 處、Ch06 79 處、Ch07 85 處、Ch08 19 處、Ch09 14 處）皆正常轉譯為 MathJax，0 處 `merror`；初檢捕獲的 Ch09 `$1$–$4\text{ MB}$` 與 Ch06 `($O(K)$)` 行內解析邊界均已修正並推送複驗為 0 處未解析 `$` 或 `**`。 |
| GitHub Mermaid 渲染 | 互補流程時序圖（Ch05 2 張、Ch06 1 張、Ch08 1 張）與先前章節 Mermaid 皆於 `viewscreen.githubusercontent.com` iframe 內成功生成 SVG（`err=False`）。 |
| 講義範例截圖（2026-11-30） | 依使用者指示從 `reference/整包.pdf` P118–P270 裁切 53 張講義範例與架構圖存於 `assets/diagrams/`，以完整 `raw.githubusercontent.com` URL 嵌入 Chapter 05–09 搭配繁體中文推演，推送後以無頭 Chrome 驗證 53/53 圖片均實際載入顯示（`naturalWidth > 0`）。 |

### 尚未執行的驗收（誠實標註）

| 項目 | 狀態 | 說明 |
| --- | --- | --- |
| HackMD 實際 Note 顯示 | `NOT_RUN` | 尚無 HackMD Note URL，需從 GitHub 逐篇 Pull 後再檢查雙平台呈現（所有圖片均已採用完整 raw URL）。 |
| 真實叢集 / 節點部署測試 | `NOT_RUN` | 算例程式僅驗證有限數學與流程案例，未部署真實 HBase、HDFS、Spark、Kafka 或區塊鏈節點。 |

## 11. 2026-12-02：Chapter 01–04 講義範例圖與重點強化更新

將 `notes/01-logical-clocks-checkpointing.md` 至 `notes/04-peer-to-peer-gossip.md` 同步對齊 Chapter 05–09 的教材標準，並逐章提交：

- **Chapter 01（P18–P40）**：新增 8 張裁切講義圖（`ch01-lamport-example` 至 `ch01-recovery-line`），補入 P22/P23/P29/P31/P32/P34/P37/P38/P40 英文原文定義，強化 Lamport Clock `Clock consistency condition` 與 `Strong consistency` 的同圖並行反例（P24 的 `3 < 4`）及 Chandy-Lamport Marker FIFO 時間邊界與 50 元守恆推演。
- **Chapter 02（P41–P62）**：新增 8 張裁切講義圖（`ch02-flp-triangle` 至 `ch02-paxos-adoption`），補入 P46/P48/P52/P53/P57/P59/P60 英文原文定義，串聯 Proposer/Acceptor/Learner 生命週期、Competing Proposers Race 阻斷與 Value Adoption 強制沿用，並完整保留既有的 Learner 擴展唯讀副本算例。
- **Chapter 03（P63–P89）**：新增 6 張裁切講義圖（`ch03-hadoop-ecosystem` 至 `ch03-thundering-herd-solved`），補入 P73/P74/P79/P85/P86 英文原文定義，強化 ZAB 嚴格主備模型與專屬 FIFO 通道對比 Multi-Paxos，以及 `SEQUENCE | EPHEMERAL` 前驅監看將驚群喚醒由 $O(M)$ 降至 $O(1)$ 的量級對照。
- **Chapter 04（P90–P117）**：保留既有 `ch04-can-node-join.png` 並新增 17 張裁切講義圖（共 18 張），補入 P94/P103/P107/P108/P112/P114 英文原文定義，強化 Gossip 初期純 Pull 在 10,000 節點下的 9,999 次盲目請求壅塞對比與 Chord Finger Table 每跳距離減半的 $O(\log N)$ 路由推導。

### 實測結果（本機 + GitHub 線上實際渲染）

- **圖片目檢**：40 張 Chapter 01–04 圖片（39 張新裁切 + 1 張既有 CAN 圖）皆已產出檢核圖逐張目檢，確認無裁字、無鄰欄殘字、無 Beamer 導覽列殘留。
- **靜態語法與連結檢查**：四章 Markdown 全數通過 UTF-8、半形標點、標題無 LaTeX、無 `\operatorname`、`$` 配對、GitHub GFM `)$)` 邊界檢查與本機圖片存在性驗證（0 錯誤），`git diff --check` 通過。
- **有限算例驗證**：重跑 `python3 tools/verify-examples.py`、`python3 tools/verify-coordination-p2p.py` 與 `python3 tools/verify-remaining-chapters.py` 均全數 PASS。
- **GitHub 線上實際驗證**：
  - 40/40 個 `raw.githubusercontent.com` 圖片 URL 均回傳 HTTP 200 且檔案非空。
  - 無頭 Chrome（Playwright）實測 Ch02（8 圖、56 MathJax、4 Mermaid）、Ch03（6 圖、25 MathJax、5 Mermaid）、Ch04（18 圖、161 MathJax、8 Mermaid）與 `assets/README.md` 皆為 HTTP 200、`0` 破圖、`0` `merror`、`0` 未解析 `$` 或 `**`。
  - Ch01 初檢捕獲 5 處未解析 `$`（`$P_i$→$P_j$` 與 `$S^*$`），已於 `de26a2b` 修正並推送，直接擷取 GitHub 線上 `<article class="markdown-body">` 複驗確認 HTTP 200、`8` 圖、`240` `<math-renderer>`、`5` Mermaid、`0` 未解析 `$` 或 `**`。
- **平台範圍調整**：依使用者 2026-12-02 指示，本專案不再維護或驗收 HackMD，僅以 GitHub 為唯一發布與驗收平台（已同步清理 `AGENTS.md`、`README.md`、`notes/README.md`、`assets/README.md`）；真實叢集部署與故障注入測試仍為 `NOT_RUN`。
