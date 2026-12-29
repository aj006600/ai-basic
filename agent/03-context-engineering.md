# 第 3 章 Context engineering

> Context engineering 是決定**每次呼叫 LLM 時，context window 裡要放什麼**。目標不是放越多越好，而是用**最少的 token，給剛好足夠的資訊**。

## 3.1 和 prompt engineering 的差別

**Prompt engineering 重點在指令怎麼寫；context engineering 管理模型看到的全部內容，指令只是其中一部分。**

| | Prompt engineering | Context engineering |
|---|---|---|
| 在問什麼 | 這段指令怎麼寫比較好 | 這一步模型需要看到什麼 |
| 範圍 | 主要是 system prompt、範例 | 指令、工具定義、檢索結果、對話紀錄、memory、工具結果 |
| 什麼時候做 | 多半事先寫好 | Agent 每走一步，內容都會變，要持續調整 |

Agent 會跑很多步，工具結果一直累積，所以 agent 特別需要 context engineering。

## 3.2 為什麼不能全部放進去

**Context window 放得下，不代表模型用得好。內容越多，模型越難準確找出需要的資訊，這叫 context rot。**

常見的四種問題：

| 問題 | 例子 |
|---|---|
| 太少 | 沒給退貨規定，模型只好猜 |
| 太多 | 塞進 50 份文件，真正有用的只有一份 |
| 過時或互相矛盾 | 新舊兩版規定都在，模型用了舊的 |
| 錯誤一直留著 | 前面的錯誤結論沒清掉，後面每一步都受影響 |

所以 agent 答錯時，先看**它當時實際看到的 context**，再決定要不要改 prompt 或換模型。

## 3.3 四種常用做法

| 做法 | 意思 | 例子 |
|---|---|---|
| **Write**（寫到外面） | 把資訊存在 context window 之外 | 進度和筆記寫進檔案、[long-term memory](02-memory.md) |
| **Select**（挑選） | 只拿這一步需要的 | [RAG](../rag/01-concepts.md)、只提供相關的工具 |
| **Compress**（壓縮） | 減少已經在裡面的內容 | 把舊對話做成摘要（compaction）、清掉舊的工具結果 |
| **Isolate**（隔離） | 分到不同的 context window | 交給 sub-agent 查資料，只拿回結論 |

**Just-in-time** 是常見的挑選方式：先只給檔案路徑、標題，agent 需要時再用工具讀完整內容，不要一開始就全部載入。

## 3.4 Context 怎麼排

- **不變的放前面，會變的放後面**：system prompt、工具定義放最前面，才能用到 prompt caching（見 [Prompt caching](../llm/03-kv-cache-and-flash-attention.md#32-prompt-caching)）。最常見的錯是在 system prompt 開頭放現在時間，後面的 cache 全部失效。
- **分段標清楚**：用標題或 XML tag 分開指令、資料、問題，模型才不會把資料當成指令。
- **重要的不要埋在中間**：長文件放前面，問題和關鍵限制放最後。
