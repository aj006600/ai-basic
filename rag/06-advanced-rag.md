# 第 6 章 進階 RAG

> 進階 RAG 是在基本流程的每個階段補強：**檢索前改善問題，建 index 時改善 chunk，檢索後挑選和壓縮，必要時讓 LLM 自己決定要不要再查**。先找出錯在哪一段，再選對應的手法，不要全部加上去。

## 6.1 手法總覽 ★

| 階段 | 常用手法 | 解決什麼問題 |
|---|---|---|
| 建 index | Parent-child chunk、Contextual retrieval | Chunk 太碎，單獨看不懂 |
| 檢索前 | Query rewriting、Multi-query、Decomposition、HyDE | 問題寫得不清楚，或和文件的說法不同 |
| 檢索 | [Hybrid search](03-retrieval.md#34-hybrid-search-)、Metadata filtering | 漏掉關鍵字，或找到不該找的資料 |
| 檢索後 | [Rerank](03-retrieval.md#35-rerank-)、MMR、Context compression | 找回來的太多、太雜、互相重複 |
| 整個流程 | Agentic RAG、[GraphRAG](07-graph-rag.md) | 查一次不夠，或要串連多份文件 |

**最值得先做的是 hybrid search 加 rerank**：適用範圍廣，也不用改變整體流程。

## 6.2 檢索前：改善問題 ★

**使用者的問題常常太短、太模糊，或用詞和文件不同，先用 LLM 處理過再檢索。**

| 手法 | 做法 | 例子 |
|---|---|---|
| **Query rewriting** | 改寫成清楚、完整的問題 | 對話中問「那運費呢？」→「退貨的運費由誰負擔？」 |
| **Multi-query** | 產生多種問法分別檢索，再合併結果 | 「怎麼退錢」、「退款流程」、「申請退款」 |
| **Decomposition** | 把複雜的問題拆成子問題，分別查 | 「A 和 B 方案差在哪？」→ 查 A、查 B，再比較 |
| **HyDE** | 先讓 LLM 寫一個假設的答案，用它的 embedding 去檢索 | 答案的寫法通常比問題更像文件 |

聊天機器人幾乎一定要做 query rewriting，因為後續的問題常省略主詞，單獨拿去檢索會找不到。

HyDE 的假設答案可能是錯的，只能用來檢索，不能當成答案。

## 6.3 建 index：改善 chunk ★

**Parent-child chunk：用小 chunk 檢索，用大 chunk 回答。**

小 chunk 意思集中，比較容易找得準；大 chunk 上下文完整，比較容易答得好。所以用小的 child chunk 比對，找到後把它所屬的 parent chunk 放進 prompt。

**Contextual retrieval：建 index 前，先用 LLM 替每個 chunk 加上一小段背景說明。**

```text
原文：營收比上一季成長 3%。
加上說明：這段出自 A 公司 2025 年第二季財報。營收比上一季成長 3%。
```

代價是每個 chunk 都要呼叫一次 LLM。較便宜的做法是只加上文件標題和章節名稱。

## 6.4 檢索和檢索後：過濾、去重複與壓縮 ★

- **Metadata filtering**：用日期、類別、權限先縮小範圍。例如問「2025 年的規定」，就只找 2025 年的文件，不要只靠 embedding 分辨年份。
- **MMR（Maximal Marginal Relevance）**：挑選時同時考慮**和問題相關**，以及**和已經選的不重複**。前幾名常是內容幾乎一樣的 chunk，MMR 會換成不同面向的內容。它和 rerank 不同：rerank 只看相關性，MMR 加上多樣性。
- **Context compression**：只留下 chunk 裡和問題相關的句子，減少 token 和干擾。代價是多一個步驟，也可能刪掉重要的內容。

## 6.5 Agentic RAG ★

**一般 RAG 的流程是寫死的；agentic RAG 讓 LLM 自己決定要不要查、查什麼、查哪裡、夠不夠、要不要再查。**

| | 一般 RAG | Agentic RAG |
|---|---|---|
| 誰決定流程 | 程式 | LLM |
| 檢索次數 | 固定，通常一次 | 依結果決定 |
| 適合 | 單純的問題 | 要查好幾次才能回答的複雜問題 |
| 代價 | 便宜、快 | 較慢、較貴，可能重複查或停不下來 |

最常見的實作是把檢索包成一個工具，交給 [ReAct](../agent/01-agent-and-react.md#13-react) 那樣的迴圈，並設定次數上限。

兩個相關的做法，重點都是**檢查檢索結果好不好**：

- **CRAG（Corrective RAG）**：先評估找回來的文件，不夠好就改用其他來源，例如網路搜尋。
- **Self-RAG**：訓練模型自己判斷要不要檢索、文件有沒有用、答案有沒有根據。

## 6.6 怎麼選 ★

依[除錯的順序](05-evaluation.md#52-答錯時怎麼檢查-)找出問題，再選手法：

| 症狀 | 先試什麼 |
|---|---|
| 專有名詞、型號找不到 | Hybrid search |
| 找得到，但排在很後面 | Rerank |
| 問法和文件的用詞差很多 | Query rewriting、HyDE |
| 對話中的後續問題答錯 | Query rewriting |
| 找到對的 chunk，但內容不完整 | Parent-child chunk |
| 找回來的內容都差不多 | MMR |
| 一題要查好幾件事 | Decomposition，再考慮 agentic RAG |

最常見的錯：一開始就把所有手法加上去。每一種都會增加延遲、費用和除錯難度，所以**一次加一種，用同一組測試題比較前後**，有變好才留下。
