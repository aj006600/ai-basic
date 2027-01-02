# 第 2 章 建立 index

> 把文件切成大小適中、單獨看也看得懂的 **chunk**，用 embedding model 算成向量，連同原文和 metadata 存進 vector DB。資料沒整理好，後面怎麼檢索都找不到。

這章假設文件已經是乾淨的文字。PDF、Excel、圖片要先解析，見[多種格式的文件](08-multi-format-documents.md)。

## 2.1 Chunking ★

**把文件切成小段再檢索。太小會缺少上下文，太大會混入不相關的內容，讓 embedding 失焦。**

| 做法 | 說明 |
|---|---|
| Fixed-size | 固定 token 數切一段，最簡單，但可能把句子切斷 |
| 依結構 | 依標題、段落切，保留完整的意思，適合有結構的文件 |
| Semantic | 依語意變化切，成本較高 |

相鄰的 chunk 通常會有 **overlap**，避免重要的內容剛好被切在邊界。常見的起點是幾百個 token 加 10–25% overlap，再用自己的資料測試調整，沒有適合所有文件的大小。

最常見的錯：chunk 單獨看不知道在講什麼，例如「營收成長 3%」沒說是哪家公司、哪一季。改法是在 chunk 前面加上文件標題、章節名稱。

## 2.2 Embedding

**Embedding 把文字變成向量，意思相近的文字，向量也相近。**

最常見的錯：文件和問題用了**不同的 embedding model**。不同模型的向量不能互相比較，換模型就要把所有文件重新算一次。

## 2.3 Vector DB

**Vector DB 存向量，並提供相似度搜尋和 metadata 過濾，例如 pgvector、Qdrant、Milvus、Pinecone。**

每個 chunk 連同原文和 metadata 一起存：來源用來附出處，日期用來篩選時間範圍，權限用來過濾使用者不能看的資料。
