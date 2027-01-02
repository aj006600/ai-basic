# 第 5 章 訓練與 fine-tuning

> LLM 的訓練分三步：**pretraining 學語言和知識，SFT 學會照指令回答，RLHF 學會人類偏好的回答**。自己做 fine-tuning 時最常用 **LoRA**：凍結原本的權重，只訓練一小部分新增的參數。

## 5.1 LLM 怎麼訓練出來

| 階段 | 用什麼資料 | 學到什麼 |
|---|---|---|
| Pretraining | 大量文字 | 預測下一個 token，從中學到語言和知識 |
| SFT（Supervised Fine-Tuning） | 「指令 → 理想回答」 | 照指令回答問題 |
| RLHF 等偏好訓練 | 人類對不同回答的比較 | 產生人類比較喜歡的回答：有用、安全 |

只做完 pretraining 的叫 **base model**，它只會接續文字：問它一個問題，它可能接著寫出更多問題。經過後兩步才是平常使用的 **instruct / chat model**。

Pretraining 的資料量和成本都是最大的，所以一般公司不會從頭訓練，而是拿現成的模型來用或做 fine-tuning。

## 5.2 RLHF 與 DPO ★

**兩者都是用「哪個回答比較好」的資料來調整模型，差在需不需要另外訓練 reward model。**

RLHF（Reinforcement Learning from Human Feedback）的步驟：

1. 同一個問題產生多個回答，由人排出好壞。
2. 用這些資料訓練 **reward model**，學會替回答打分數。
3. 用 reinforcement learning（常見的是 PPO）調整 LLM，讓它的回答得到更高分，同時限制它不要偏離原本的模型太多。

| | RLHF（PPO） | DPO |
|---|---|---|
| Reward model | 需要 | 不需要，直接用偏好資料訓練 |
| 複雜度 | 較高，訓練較不穩定 | 較簡單，像一般的 supervised training |

常見的問題是 **reward hacking**：模型學會討好評分，而不是真的答得更好，例如回答變得又長又愛附和使用者。

## 5.3 LoRA 與 QLoRA

**Full fine-tuning 更新所有權重，很吃 GPU 記憶體。LoRA 凍結原本的權重 $W$ ，只訓練兩個小矩陣 $A$ 和 $B$ ：**

$$
W' = W + BA
$$

例如 $W$ 是 4096 × 4096，約 1,678 萬個參數。Rank 設為 8 時， $B$ 是 4096 × 8、 $A$ 是 8 × 4096，合計約 6.6 萬個，只有原本的 0.4%。

| | Full fine-tuning | LoRA | QLoRA |
|---|---|---|---|
| 訓練的參數 | 全部 | 只有 $A$ 和 $B$ | 只有 $A$ 和 $B$ |
| 原本的權重 | 會更新 | 凍結 | 凍結，並量化成 4-bit |
| GPU 記憶體 | 最多 | 少 | 更少 |

LoRA 的另一個好處：訓練結果是很小的 adapter 檔案，同一個 base model 可以搭配多個 adapter，對應不同的任務。

**Rank（r）** 越大，能學的越多，但參數也越多，越容易 overfitting。

LoRA 這類只訓練少量參數的方法，統稱 **PEFT**（Parameter-Efficient Fine-Tuning）。

## 5.4 Distillation（模型蒸餾）

**讓小模型（student）學習大模型（teacher）的輸出，用較低的成本得到接近的效果，通常針對特定任務。**

| 做法 | Student 學什麼 | 條件 |
|---|---|---|
| 學機率分布（soft label） | Teacher 對每個 token 的機率 | 要拿得到 teacher 的機率，通常是開源模型 |
| 學產生的回答 | Teacher 寫的回答，當成 SFT 的訓練資料 | 只要能呼叫 teacher，現在 LLM 最常見 |

**為什麼 soft label 有用**：正確答案只說「這是貓」，teacher 的機率還會說「90% 是貓、9% 是狗、1% 是車」，多了「貓和狗比較像」的資訊。

常和 quantization 一起被問，兩者都是讓模型更便宜，也可以一起用：

| | Distillation | Quantization |
|---|---|---|
| 做法 | 訓練另一個較小的模型 | 同一個模型，用較低的精度儲存 |
| 需要訓練 | ✓ | 通常不用 |
| 代價 | 要準備資料和訓練，沒教到的任務可能變差 | 品質可能略降 |

**要注意**：teacher 的錯誤和偏見也會被學進去，所以產生的資料要先篩選。另外，很多商用模型的條款限制用它的輸出訓練競爭的模型，使用前要先確認。

## 5.5 什麼時候該做 fine-tuning

**依序嘗試：先改 prompt，缺知識加 RAG，行為還是不穩定才做 fine-tuning。**

| 適合 | 不適合 |
|---|---|
| 固定的語氣或輸出格式 | 加入常更新的知識 |
| 特定任務，例如分類、抽取 | 需要附上出處 |
| 用小模型達到大模型在某個任務上的效果，降低費用和延遲 | 還沒試過 prompt，或沒有評估資料 |

做的時候最重要的三件事：

- **資料品質比數量重要**：模型會照著學，錯誤和不一致也會學進去。
- **先留好測試資料**：和 fine-tuning 前的模型比較，才知道有沒有變好。
- **檢查原本的能力**：只針對新任務訓練，可能讓其他能力變差，叫 **catastrophic forgetting**。

最常見的誤解：把公司文件拿去 fine-tuning，模型就會記得內容。它學到的事實不可靠，也無法附上出處，文件一改又要重新訓練，這種需求應該用 RAG。
