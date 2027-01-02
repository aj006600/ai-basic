# 第 8 章 LLM API

> 呼叫 LLM API 就是**送出一串 messages，拿回一段文字，以及「為什麼停下來」**。API 不會記得上一次的內容，所以每次都要把需要的對話帶上。

## 8.1 Messages 的角色

**每則訊息都有角色，模型依角色判斷這段話是誰說的。**

| 角色 | 內容 |
|---|---|
| **system** | 開發者設定的角色、規則、輸出格式 |
| **user** | 使用者的輸入 |
| **assistant** | 模型之前的回覆 |

```python
messages = [
    {"role": "system", "content": "你是客服，只回答退貨問題。"},
    {"role": "user", "content": "可以退貨嗎？"},
    {"role": "assistant", "content": "可以，收到商品 7 天內。"},
    {"role": "user", "content": "那運費誰付？"},   # 要帶上前面的對話，模型才知道在問什麼
]
```

**沒有 system 會怎樣**：一樣會回答，只是用模型預設的行為，範圍和風格比較難控制。

各家的寫法略有不同：OpenAI 較新的模型用 `developer` 取代 `system`，Claude 的 system prompt 通常放在獨立的 `system` 參數。

## 8.2 `max_tokens` ★

**限制的是 output，不是 input。** 它只是上限：到了就直接截斷，模型不會因此把回答寫得更精簡。想要短的回答，要寫在 prompt 裡。

**和 context window 的關係**：input 加上 output 不能超過 context window，所以 input 越長，能留給 output 的越少。

**Reasoning 模型要設大一點**：思考用的 token 通常也算在這個上限裡，設太小可能還沒開始回答就被截斷。

OpenAI 的 Chat Completions 已經改用 `max_completion_tokens`，意思相同。

## 8.3 為什麼停下來 ★

**每次都要檢查停止的原因，不能假設回答是完整的。**

| 原因 | OpenAI `finish_reason` | Claude `stop_reason` | 怎麼處理 |
|---|---|---|---|
| 正常結束 | `stop` | `end_turn` | 直接使用 |
| 到達 output 上限 | `length` | `max_tokens` | 回答被截斷，提高上限或請它接著寫 |
| 要呼叫工具 | `tool_calls` | `tool_use` | 執行工具，把結果傳回去 |

最常見的錯：輸出 JSON 時被截斷，程式解析失敗，卻以為是模型格式寫錯。

## 8.4 Streaming ★

**設定 `stream=True` 後，伺服器用 SSE（Server-Sent Events）一段一段送回來，每段只有新增的內容（delta），客戶端依順序接起來就是完整的回覆。**

以 OpenAI 的 Chat Completions 為例：

```text
data: {"choices": [{"delta": {"content": "可以"}, "finish_reason": null}]}
data: {"choices": [{"delta": {"content": "退貨"}, "finish_reason": null}]}
data: {"choices": [{"delta": {}, "finish_reason": "stop"}]}
data: [DONE]
```

```python
parts = []
for chunk in stream:
    if not chunk.choices:          # 有些 chunk 沒有內容，例如只回報用量
        continue
    choice = chunk.choices[0]
    if choice.delta.content:       # 最後一段的 delta 可能是空的
        parts.append(choice.delta.content)
    if choice.finish_reason:
        reason = choice.finish_reason
answer = "".join(parts)
```

- **怎麼知道結束**：先收到 `finish_reason`，最後是 `data: [DONE]`。Claude 的事件名稱不同，最後是 `message_stop`，但一樣是把 delta 接起來。
- **工具的參數也是一段一段來**：要等全部接完，才能解析 JSON。
- **中途可能斷線**：沒收到停止的原因，就要當成不完整。
