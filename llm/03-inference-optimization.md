# 第 3 章 LLM 推論加速

> 四個最常被問的技術：**KV cache** 不重算前面的 token；**FlashAttention** 少搬資料；**continuous batching** 讓 GPU 不閒置；**quantization** 用較低的精度省記憶體。vLLM 這類推論引擎把它們整合在一起。

## 3.1 KV cache

**生成時把前面 token 算過的 K 和 V 存起來，下一步只要算新的 token，不用整段重算。**

可以重用，是因為 causal mask（見 [Transformer](02-transformer.md#25-encoder-與-decoder)） 讓前面的 token 看不到後面，後面接什麼都不會改變它們的 K 和 V。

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

## 3.4 LLM 部署與 vLLM

**自己部署時，目標是讓同一張 GPU 同時服務更多人。vLLM 是最常見的開源推論引擎，核心是下面兩個技術。**

| 技術 | 原本的問題 | 怎麼解決 |
|---|---|---|
| **Continuous batching** | 一批請求要等最長的那個完成，才能換下一批，GPU 有一部分在空等 | 每產生一個 token 就檢查一次，有請求完成就馬上補新的進來 |
| **PagedAttention** | 不知道回答會多長，只好替每個請求預留一大塊 KV cache，很多都沒用到 | 把 KV cache 切成小塊，需要時才分配，像作業系統的記憶體分頁 |

什麼時候自己部署：

| 用 API | 自己部署 |
|---|---|
| 剛開始、用量不穩定 | 用量大而且穩定，算過比較便宜 |
| 需要最強的模型 | 開源模型已經夠用，或要用自己 fine-tuning 的模型 |
| 不想維護 GPU | 資料不能送到外部 |

兩個最常看的指標：

- **TTFT（Time To First Token）**：送出請求到第一個 token 出現的時間，影響使用者的感受。
- **Throughput**：每秒總共產生多少 token，影響成本。

兩者要取捨：同時處理的請求越多，throughput 越高，但每個人可能等得更久。

## 3.5 Quantization 與 GPU 記憶體

**用較低的精度存模型的權重，例如 16-bit 改成 4-bit，省記憶體，通常也更快，代價是品質可能下降。**

70 億參數的模型，只算權重：

| 精度 | 每個參數 | 需要的記憶體 |
|---|---:|---:|
| 16-bit | 2 bytes | 約 14 GB |
| 8-bit | 1 byte | 約 7 GB |
| 4-bit | 0.5 byte | 約 3.5 GB |

8-bit 的品質通常很接近原本的模型，4-bit 的影響比較大，要用自己的測試題比較過再決定。

實際還要加上 KV cache，所以不能只看權重大小來選 GPU：

**GPU 記憶體 = 模型權重 + KV cache + 運算時的暫存空間**

權重的大小是固定的，剩下的才能給 KV cache。每個請求越長、同時的請求越多，需要的 KV cache 越大。**記憶體不夠時有四個方向**：

| 方向 | 代價 |
|---|---|
| 縮短每個請求的長度上限 | 太長的請求會被拒絕 |
| 減少同時處理的請求 | Throughput 下降，要排隊 |
| Quantization | 品質可能下降 |
| 加 GPU，把模型拆到多張上 | 成本增加，GPU 之間要溝通 |

對應到 vLLM 最常調整的參數（**2026 年 12 月，v0.36.0**；參數和預設值常改，使用前先查官方文件）：

| 參數 | 做什麼 | 什麼時候要動 |
|---|---|---|
| `--max-model-len` | 一個請求的最大長度（prompt + output） | KV cache 不夠時，調低到實際需要的長度，或設 `auto` |
| `--max-num-seqs` | 最多同時處理幾個請求 | 記憶體不夠時調低 |
| `--tensor-parallel-size` | 把模型拆到幾張 GPU | 一張放不下時 |
| `--max-num-batched-tokens` | 每一步最多處理幾個 token | 調高有利 TTFT 和 throughput，調低讓後續輸出更順 |
| `--gpu-memory-utilization` | 可以用多少比例的 GPU 記憶體 | GPU 還要給別的程式用時才調低 |

其他大多用預設值就好。`--gpu-memory-utilization` 在這一版的 NVIDIA、AMD GPU 上預設是 1.0，不用再照舊教學設成 0.9，設低只會讓 KV cache 變小。
