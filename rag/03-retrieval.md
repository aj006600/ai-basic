# 第 3 章 檢索

> 先用 **hybrid search**（vector search 加 keyword search）快速找出候選，再用 **rerank** 挑出最相關的幾個放進 prompt。

## 3.1 Vector search

**把問題也算成向量，找出和它最接近的 chunk。**

- **Cosine similarity**：最常用的相似度，比較兩個向量的**方向**，不受長度影響，範圍是 −1 到 1，越大越相似。向量都正規化成長度 1 時，和內積相同。
- **ANN（Approximate Nearest Neighbor）**：資料量大時，逐一比對太慢，改找「大致最近」的，用一點準確度換取速度。最常見的演算法是 **HNSW**。

## 3.2 Hybrid search

**Vector search 擅長找意思相近的，keyword search 擅長找字面相同的，兩個一起用就是 hybrid search。**

| | Keyword search（BM25） | Vector search |
|---|---|---|
| 擅長 | 專有名詞、產品型號、錯誤代碼 | 同義詞、換句話說 |
| 弱點 | 不懂同義詞 | 可能漏掉完全相同的關鍵字 |

兩邊的分數單位不同，不能直接相加，常用 **RRF**（Reciprocal Rank Fusion）依**名次**合併。

## 3.3 Rerank

**Rerank 是對找回來的候選再精細排序一次：先快速找出幾十到上百個，再挑出最相關的幾個放進 prompt。**

| | Bi-encoder（檢索用的 embedding） | Cross-encoder（rerank） |
|---|---|---|
| 做法 | 問題和文件**分開**算向量再比較 | 問題和文件**一起**輸入模型，直接算相關分數 |
| 速度 | 快，文件向量可以事先算好 | 慢，每一對都要即時算 |
| 準確度 | 較低 | 較高 |

所以用 bi-encoder 從大量資料裡篩選，再用 cross-encoder 處理少量候選。
