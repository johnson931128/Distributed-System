# Distributed Systems 學習筆記

將國立成功大學 Prof. Hung-Chang Hsiao 的 Distributed Systems (Fall 2026) 講義擴寫成可推演, 除錯與比較設計的工程筆記. 使用繁體中文與 American English 技術名詞; 以完整協定, 數值案例, 故障反例與附解析的英文單選題為主.

**Chapter 00–09 (P1–P270) 已全數整理完畢.** 從正常案例和圖解引入機制, 再解釋故障, 正確性與限制, 並涵蓋課堂標註的核心考點. 使用者已確認的學習進度為 P1–P62, Chapter 03–09 已整理, 待閱讀. [筆記目錄](notes/README.md)

## 章節索引與進度

| 章節 | 合併講義實體頁碼 | GitHub 筆記 | 進度 |
| --- | --- | --- | --- |
| 00 Course Introduction | P1–P17 | [課程簡介](notes/00-course-introduction.md) | 已學習/已撰寫 |
| 01 Logical Clocks, Global States & Checkpointing | P18–P40 | [邏輯時鐘與回復](notes/01-logical-clocks-checkpointing.md) | 已學習/已撰寫 |
| 02 Fault Tolerance, Paxos & Raft | P41–P62 | [容錯與共識](notes/02-fault-tolerance-paxos-raft.md) | 已學習/已撰寫 |
| 03 ZooKeeper | P63–P89 | [分散式協調服務](notes/03-zookeeper.md) | 已整理/待閱讀 |
| 04 P2P & Gossip | P90–P117 | [P2P, Gossip 與 DHT](notes/04-peer-to-peer-gossip.md) | 已整理/待閱讀 |
| 05 Consistency, Replication & Transactions | P118–P155 | [資料一致性與交易](notes/05-consistency-replication-transactions.md) | 已整理/待閱讀 |
| 06 LevelDB & HBase | P156–P182 | [儲存引擎與 HBase](notes/06-leveldb-hbase.md) | 已整理/待閱讀 |
| 07 HDFS, MapReduce, YARN & Spark | P183–P210 | [大數據儲存與運算](notes/07-hdfs-mapreduce-yarn-spark.md) | 已整理/待閱讀 |
| 08 Kafka & Stream Processing | P211–P238 | [資料串流與 Kafka](notes/08-kafka-stream-processing.md) | 已整理/待閱讀 |
| 09 Blockchain Foundations | P239–P270 | [區塊鏈基礎](notes/09-blockchain-foundations.md) | 已整理/待閱讀 |

全課程縮寫, 專有名詞與操作 API 索引見 [全課程名詞大全](notes/glossary.md).

## 教材與來源

`reference/整包.pdf` 已確認 270 頁, 章節邊界與上述頁碼相符. `reference/Distributed_Systems_4.pdf` 是 van Steen/Tanenbaum 的 *Distributed Systems* 第四版, 題名頁 Version 4.03x, 共 685 頁; 它是原理補充, 不能與講義頁碼混用. 完整身份, 版本差異, 重複內容比對與圖表核對見 [教材紀錄](reference/README.md).

兩份 PDF 由使用者保留本機; `.gitignore` 排除 `reference/*.pdf`. 本專案不再散布原始教材, 不以整頁投影片或書籍圖片代替自行撰寫的說明.

主要延伸來源:

- Lamport, [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf).
- Chandy, Lamport, [Distributed Snapshots](https://lamport.azurewebsites.net/pubs/chandy.pdf).
- Netzer, Xu, [Necessary and Sufficient Conditions for Consistent Global Snapshots](https://cs.brown.edu/research/pubs/techreports/reports/93/cs93-32.pdf).
- Lamport, [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf).
- Fischer, Lynch, Paterson, [Impossibility of Distributed Consensus with One Faulty Process](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf).
- Ongaro, Ousterhout, [Raft Extended Version](https://raft.github.io/raft.pdf).
- [原文書作者頁](https://www.distributed-systems.net/index.php/books/ds4/), [Raft 資源](https://raft.github.io/), [etcd v3.6 Learner 文件](https://etcd.io/docs/v3.6/learning/design-learner/).

ZooKeeper, Gossip, CAN, Chord 與 CFS 的技術細節另參考原始論文及官方文件. 改版也對照原文書與 MIT 6.5840 的 Introduction, Raft 和 ZooKeeper 講義. 各篇章末列出使用範圍及投影片對照, 原始文獻的本機下載對照見教材紀錄. [MIT 6.5840 課程表](https://pdos.csail.mit.edu/6.824/schedule.html) · [教材紀錄](reference/README.md)

## 閱讀與圖表規範

本 Repository 以 GitHub `main` branch 作為唯一版本來源與閱讀平台:

1. 各章筆記位於 `notes/*.md`, 彼此以相對連結導覽; 全課程索引見 [筆記目錄](notes/README.md) 與 [全課程名詞大全](notes/glossary.md).
2. 公開講義範例截圖集中存放於 [assets/diagrams/](assets/README.md), 並搭配互補的內嵌 Mermaid 圖表與繁體中文文字推演.
3. 所有數學公式皆使用 GitHub 相容的 LaTeX 語法, 例如 $q=\left\lfloor\frac{N}{2}\right\rfloor+1$; Markdown 標題不使用 LaTeX.

## 驗證紀錄

教材文字, 講義圖表與有限算例皆已核對; 本機靜態檢查, Python 算例程式與 GitHub 線上實際渲染驗證結果均記錄於 [驗證紀錄](VALIDATION.md).

Chapter 00–09 (P1–P270) 與全課程名詞大全皆已完成整理, 推送並通過 GitHub 線上實際顯示驗證.
