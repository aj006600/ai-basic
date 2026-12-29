# 第 3 章 KV cache 與 FlashAttention

> 兩者都讓 [Transformer](02-transformer.md) 跑得更快，但解決不同的問題：**KV cache 不重算**前面 token 的 K 和 V，用記憶體換速度；**FlashAttention 少搬資料**，結果不變，還更省記憶體。

## 3.1 KV cache

**生成時把前面 token 算過的 K 和 V 存起來，下一步只要算新的 token，不用整段重算。**

可以重用，是因為 causal mask 讓前面的 token 看不到後面，後面接什麼都不會改變它們的 K 和 V。

代價是佔記憶體：對話越長、同時服務的人越多，KV cache 越大。

LLM 的回應分兩個階段：

| 階段 | 做什麼 | 主要影響 |
|---|---|---|
| Prefill | 平行處理整段 prompt，建立 KV cache | 第一個 token 要等多久（TTFT） |
| Decode | 一次產生一個 token | 後續輸出的速度 |

## 3.2 Prompt caching

**Prompt caching 是同樣的概念用在不同請求之間：開頭完全相同的部分可以重用。**

所以 prompt 要把**不變的內容放前面**（system prompt、文件），**會變的放後面**（使用者的問題）。

## 3.3 FlashAttention

**FlashAttention 是 attention 在 GPU 上更快、更省記憶體的算法，結果和標準的 attention 相同，不是近似。**

**瓶頸在哪裡**：標準做法會把 $n \times n$ 的分數矩陣整個存進 GPU 的主記憶體（HBM），再讀回來做 softmax。序列一長，時間大多花在**搬資料**，不是計算。

**怎麼解決**：把矩陣切成小塊，每塊在 GPU 晶片上很快但很小的記憶體（SRAM）裡算完，直接累加到結果，不存整個 $n \times n$ 矩陣。

| | 標準 attention | FlashAttention |
|---|---|---|
| 計算量 | $O(n^2)$ | $O(n^2)$ ，沒有減少 |
| 額外的記憶體 | $O(n^2)$ | $O(n)$ |
| 結果 | | 相同（只有浮點數誤差） |

最常見的誤解：以為它把計算量降到 $O(n)$ 。它減少的是**記憶體用量和搬資料的次數**。

實務上不用自己寫：PyTorch 的 `scaled_dot_product_attention` 會在硬體和輸入支援時自動選用。

常和 KV cache 搞混，兩者解決不同的問題，可以一起用：

| | KV cache | FlashAttention |
|---|---|---|
| 省什麼 | 不重算前面 token 的 K 和 V | 不存整個分數矩陣，少搬資料 |
| 用在哪 | 生成時 | 訓練和生成都可以，序列長時效果最明顯 |
| 對記憶體 | 會多佔記憶體 | 減少記憶體 |
