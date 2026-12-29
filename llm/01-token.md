# 第 1 章 Token

> Token 是 LLM 處理文字的最小單位。LLM 做的事就是**根據前面的 token，一次預測下一個 token**；費用和長度上限也都用 token 計算。

## 1.1 Token 是什麼

**Tokenizer 把文字切成 token，再換成整數 ID。模型看到的是 ID，不是文字。**

文字 → token → token ID → embedding（向量）→ 模型

現在的 LLM 大多用 **subword** 切法，介於字元和單字之間：

| 切法 | `unhappiness` 切成 | 問題 |
|---|---|---|
| Word | `unhappiness` | 詞彙表太大，沒看過的字無法處理 |
| Character | `u` `n` `h` `a` … | 序列太長，單一字元沒什麼意義 |
| **Subword** | `un` `happiness`（示意） | 兩邊折衷：常見的字保持完整，少見的字拆成小塊 |

不同模型的 tokenizer 不一樣，同一段文字的 token 數也會不同。

## 1.2 BPE

**BPE（Byte Pair Encoding）是最常見的 subword 演算法：從最小的單位開始，反覆把最常相鄰出現的一對合併成新的 token，直到詞彙表達到設定的大小。**

例如語料裡 `l` 和 `o` 最常相鄰，就合併成 `lo`；接著 `lo` 和 `w` 最常相鄰，再合併成 `low`。

這樣常見的字會是一個 token，沒看過的字也能拆成已知的小塊，不會有無法處理的字。

## 1.3 Token 對應用的影響

- **費用**：API 依 token 數計費，input 和 output 分開算，output 通常比較貴。
- **速度**：output 是一個一個 token 產生的，所以回答越長越慢。Streaming 不會縮短總時間，但使用者能更早看到第一個字。
- **估算**：英文大約 1 個 token 是 4 個字元。中文的差異比較大，要用該模型的 tokenizer 實際算。

常被問的例子：為什麼 LLM 會數錯 `strawberry` 有幾個 `r`？因為模型看到的是 token，不是一個一個字母。

## 1.4 Context window

**Context window 是模型一次能處理的 token 上限，system prompt、對話紀錄、檢索到的資料、這次的 output 通常都算在內。**

放得下不代表效果好。內容越長：

- 越貴、越慢。
- 模型越容易漏掉重點，尤其是放在中間的資訊，這個現象叫 **lost in the middle**。

所以只放需要的內容，這也是需要 [RAG](../rag/01-concepts.md) 和管理 [Memory](../agent/02-memory.md) 的原因。

## 1.5 Temperature 與 top-p

**模型每一步輸出的是所有 token 的機率，再從中抽一個。Temperature 和 top-p 控制怎麼抽。**

| 參數 | 做什麼 | 調低 | 調高 |
|---|---|---|---|
| Temperature | 調整機率分布的形狀 | 集中在高機率的 token，較穩定 | 分布較平均，較多樣 |
| Top-p | 只從累積機率達到 p 的前幾個 token 裡抽 | 候選較少 | 候選較多 |

抽取、分類適合低 temperature，發想、寫作可以調高。通常只調其中一個。有些新模型的 API 已經不開放調整，要靠 prompt 控制。

最常見的誤解：temperature 設 0 就不會有 hallucination。它只是讓輸出**比較固定**，不會讓內容變正確，也不保證每次完全一樣。
