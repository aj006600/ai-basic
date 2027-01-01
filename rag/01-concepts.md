# 第 1 章 RAG 觀念

> RAG（Retrieval-Augmented Generation）是**先檢索相關資料，放進 prompt，再讓 LLM 根據資料回答**。答案的品質取決於有沒有找到對的資料，所以檢索和生成要分開評估。

## 1.1 為什麼需要 RAG

LLM 的知識停在訓練資料的時間點，也不知道公司內部的資料，不知道時還可能編出答案（hallucination）。RAG 在回答時才提供資料，所以：

- 資料能隨時更新，不用重新訓練。
- 答案可以附上出處，方便查證。
- 減少 hallucination，但**不能完全消除**。

最常被問的比較：

| | RAG | Fine-tuning | 全部放進 prompt |
|---|---|---|---|
| 改變什麼 | 模型看到的資料 | 模型的權重 | 模型看到的資料 |
| 適合 | 資料多、常更新、需要出處 | 固定的語氣、格式、特定任務的行為 | 資料少，放得進 context window |
| 更新資料 | 更新 index 就好 | 要重新訓練 | 直接換掉 |

簡單記：**缺知識用 RAG，要改行為用 fine-tuning**，兩者可以一起用。先試 prompt，不夠再考慮這兩個。

## 1.2 整體流程

```mermaid
flowchart LR
    subgraph indexing["事先準備：建立 index"]
        D["文件"] --> C["Chunking"] --> E["Embedding"] --> V[("Vector DB")]
    end
    subgraph query["收到問題時：檢索並回答"]
        Q["問題"] --> R["檢索"] --> K["Rerank"] --> P["組 prompt"] --> G["LLM 生成"]
    end
    V --> R
```

- **事先準備**：文件清理後切成 chunk，算出 embedding，連同原文和 metadata（來源、日期、權限）存起來。
- **收到問題時**：找出和問題相關的 chunk，重新排序，挑前幾個放進 prompt，讓 LLM 回答。
