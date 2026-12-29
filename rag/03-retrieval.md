# 第 3 章 檢索

> 先用 **hybrid search**（vector search 加 keyword search）快速找出候選，再用 **rerank** 挑出最相關的幾個放進 prompt。

## 3.1 Vector search

**把問題也算成向量，找出和它最接近的 chunk。**

- **Cosine similarity**：最常用的相似度，比較兩個向量的**方向**，不受長度影響，範圍是 −1 到 1，越大越相似。向量都正規化成長度 1 時，和內積相同。
- **ANN（Approximate Nearest Neighbor）**：資料量大時，逐一比對太慢，改找「大致最近」的，用一點準確度換取速度。最常見的演算法是 **HNSW**。

## 3.2 Keyword search：TF-IDF 與 BM25

**TF-IDF 用來算一個詞對一份文件有多重要：在這份文件裡出現越多次，而且在其他文件裡越少見，分數越高。**

$$
\text{TF-IDF} = \text{TF} \times \text{IDF}, \quad \text{IDF} = \log\frac{N}{df}
$$

- **TF（Term Frequency）**：這個詞在這份文件裡出現幾次。
- **IDF（Inverse Document Frequency）**： $N$ 是文件總數， $df$ 是有幾份文件包含這個詞。越少文件有，IDF 越高。

例如總共 3 份文件，某一份裡「商品」和「保固」都出現 2 次：

| 詞 | TF | 幾份文件有 | IDF | TF-IDF |
|---|---:|---:|---:|---:|
| 商品 | 2 | 3 | log(3/3) = 0 | 0 |
| 保固 | 2 | 1 | log(3/1) ≈ 1.10 | 2.20 |

「商品」每份文件都有，沒辦法用來區分，所以是 0 分；「保固」才能代表這份文件。查詢時，把問題裡每個詞的分數加起來，就能替文件排名。

**BM25 是 TF-IDF 的改良版**，也是現在 keyword search 最常用的演算法，主要改了兩點：

| | TF-IDF | BM25 |
|---|---|---|
| 同一個詞重複出現 | 分數一直等比例增加 | 增加越來越慢，出現 20 次不會比 10 次重要兩倍 |
| 文件長度 | 基本版不考慮，長文件容易佔便宜 | 依長度調整，長文件不會只因為字多就高分 |

兩者都只比對**字面**，不懂語意：搜「退錢」找不到只寫「退款」的文件。中文還要先斷詞，斷得不好就會找不到。

## 3.3 Sparse vector 與 dense vector

**Dense vector 用一串數字表示整體的意思；sparse vector 的每個維度對應一個詞，數值是這個詞的重要程度，絕大多數是 0。**

| | Dense vector | Sparse vector |
|---|---|---|
| 長相 | `[0.12, -0.53, 0.08, …]` | `{退貨: 1.0, 運費: 1.5, 負擔: 0.6}` |
| 維度 | 幾百到幾千，幾乎都有值 | 詞彙表的大小，可達幾萬以上，只存不是 0 的 |
| 怎麼產生 | Embedding model | BM25、TF-IDF，或 SPLADE 這類模型 |
| 擅長 | 同義詞、換句話說 | 專有名詞、型號、關鍵字 |
| 看得出為什麼找到 | 很難 | 可以，看是哪些詞對上 |
| 常用的 index | HNSW | Inverted index（記錄每個詞出現在哪些文件） |

分數用內積計算，只有**兩邊都有的詞**才會得分。例如問題是 `{退貨: 1.2, 運費: 0.8}`，和上表的文件相比：1.2 × 1.0 + 0.8 × 1.5 = 2.4。

Sparse vector 有兩種來源：

- **統計方法**（BM25、TF-IDF）：依詞出現的次數計算，不用模型，快又便宜，但只認得字面相同的詞。
- **Learned sparse**（例如 **SPLADE**）：用模型決定每個詞的權重，還會**補上相關的詞**。文件只寫「退款」，也可能得到「退錢」的權重，所以能找到部分同義詞。代價是要跑模型，比 BM25 慢。

最常見的誤解：以為 sparse 就是 BM25。BM25 只是其中一種，learned sparse 也是。

## 3.4 Hybrid search

**Vector search 擅長找意思相近的，keyword search 擅長找字面相同的，兩個一起用就是 hybrid search。**

也常說成 **dense + sparse**：dense 是 vector search，sparse 是 BM25 或 SPLADE。

| | Keyword search（BM25） | Vector search |
|---|---|---|
| 擅長 | 專有名詞、產品型號、錯誤代碼 | 同義詞、換句話說 |
| 弱點 | 不懂同義詞 | 可能漏掉完全相同的關鍵字 |

兩邊的分數單位不同，不能直接相加，常用 **RRF**（Reciprocal Rank Fusion）依**名次**合併。

## 3.5 Rerank

**Rerank 是對找回來的候選再精細排序一次：先快速找出幾十到上百個，再挑出最相關的幾個放進 prompt。**

| | Bi-encoder（檢索用的 embedding） | Cross-encoder（rerank） |
|---|---|---|
| 做法 | 問題和文件**分開**算向量再比較 | 問題和文件**一起**輸入模型，直接算相關分數 |
| 速度 | 快，文件向量可以事先算好 | 慢，每一對都要即時算 |
| 準確度 | 較低 | 較高 |

所以用 bi-encoder 從大量資料裡篩選，再用 cross-encoder 處理少量候選。
