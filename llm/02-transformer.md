# 第 2 章 Transformer

> Transformer 用 **self-attention** 讓每個 token 直接參考其他 token，可以平行訓練，也抓得到長距離的關係。現在的 LLM 大多是 **decoder-only** 的 Transformer。

## 2.1 為什麼取代 RNN

| | RNN | Transformer |
|---|---|---|
| 處理方式 | 一個接一個，要等前一步算完 | 整段序列同時算 |
| 訓練 | 難以平行，慢 | 能充分利用 GPU 平行運算 |
| 長距離關係 | 資訊一步一步傳，容易遺失 | 任兩個 token 可以直接互相參考 |
| 代價 | | Attention 的計算量是 $O(n^2)$ ，序列變 2 倍，計算量約變 4 倍 |

平行指的是**訓練和讀 prompt** 的時候。產生回答時，還是一次一個 token。

## 2.2 Self-attention 與 Q、K、V

**每個 token 依照和其他 token 的相關程度，把它們的資訊加權加總，得到帶有上下文的新向量。**

例如「小明把蘋果給小華，因為**他**餓了」，「他」要參考前面的人名，才知道指的是誰。

每個 token 的向量各乘上三個學出來的矩陣，得到：

- **Query（Q）**：我在找什麼。
- **Key（K）**：我有什麼特徵，用來被比對。
- **Value（V）**：我實際提供的內容。

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

1. $QK^T$ ：用 Q 和每個 K 做內積，得到相關分數。
2. 除以 $\sqrt{d_k}$ ：縮小分數。
3. softmax：把分數變成加總為 1 的權重。
4. 乘上 V：依權重加總內容。

用「他」當例子，只看三個 token（數字是示意）：

| | 小明 | 蘋果 | 小華 |
|---|---:|---:|---:|
| 縮小後的分數 | 1 | 0 | 2 |
| softmax 後的權重 | 0.24 | 0.09 | 0.67 |

「他」的新向量 = 0.24 × V(小明) + 0.09 × V(蘋果) + 0.67 × V(小華)，所以帶有最多「小華」的資訊。

叫 **self**-attention，是因為 Q、K、V 都來自**同一段序列**。如果 Q 來自一段、K 和 V 來自另一段，就是 cross-attention（見 2.5）。

常被追問：**為什麼要除以 $\sqrt{d_k}$ ？** 維度越大，內積的數值越容易變得很大，softmax 會幾乎只集中在一個 token，gradient 變得很小，難以訓練。

## 2.3 Multi-head attention

**同時做多組 attention，每組有自己的 Q、K、V 矩陣，可以學到不同的關係，最後把結果接起來，再做一次線性轉換。**

例如有的 head 關注文法，有的關注代名詞指誰。實際上每個 head 學到什麼是訓練出來的，不是人指定的。

## 2.4 Transformer block 的組成

**模型由很多個相同結構的 block 疊起來，每個 block 主要是 attention 加 FFN。**

| 元件 | 作用 |
|---|---|
| Self-attention | 讓 token **之間**交換資訊 |
| FFN（feed-forward network） | 對**每個 token 各自**做非線性轉換 |
| Residual connection | 把輸入加回輸出，讓 gradient 容易傳遞，才能疊很多層 |
| Layer normalization | 穩定數值，讓訓練更穩定 |

另外還需要 **positional encoding**：attention 本身不知道順序，沒有位置資訊就分不出「狗咬人」和「人咬狗」。原始論文把位置向量加到 embedding 上，現在的 LLM 多用 **RoPE**，在 attention 裡旋轉 Q 和 K 來表示相對位置。

## 2.5 Encoder 與 decoder

**Encoder 每個 token 能看到整段文字，適合理解；decoder 每個 token 只能看到自己和前面的 token，適合生成。**

| 架構 | 代表 | 適合 |
|---|---|---|
| Encoder-only | BERT | 分類、embedding |
| Decoder-only | GPT、Llama，現在大多數的 LLM | 文字生成 |
| Encoder-decoder | T5、原始的 Transformer | 翻譯、摘要 |

Decoder 靠 **causal mask** 擋住後面的 token：把後面位置的分數設成 $-\infty$ ，softmax 之後權重就是 0。訓練時整句答案都在輸入裡，不擋就等於偷看答案。

原始的 encoder-decoder 還有 **cross-attention**：Q 來自 decoder，K 和 V 來自 encoder，讓生成時能參考原文。

## 2.6 KV cache

**生成時把前面 token 算過的 K 和 V 存起來，下一步只要算新的 token，不用整段重算。**

可以重用，是因為 causal mask 讓前面的 token 看不到後面，後面接什麼都不會改變它們的 K 和 V。

代價是佔記憶體：對話越長、同時服務的人越多，KV cache 越大。

LLM 的回應分兩個階段：

| 階段 | 做什麼 | 主要影響 |
|---|---|---|
| Prefill | 平行處理整段 prompt，建立 KV cache | 第一個 token 要等多久（TTFT） |
| Decode | 一次產生一個 token | 後續輸出的速度 |

**Prompt caching** 是同樣的概念用在不同請求之間：開頭完全相同的部分可以重用。所以 prompt 要把**不變的內容放前面**（system prompt、文件），**會變的放後面**（使用者的問題）。

## 2.7 FlashAttention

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
