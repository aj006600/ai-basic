# 第 1 章 Agent 與 ReAct

> Agent 是**讓 LLM 在迴圈裡自己決定下一步、呼叫工具、看結果，直到完成任務**。最經典的做法是 ReAct：推理（Reasoning）和行動（Acting）交替進行。

## 1.1 Agent 是什麼

**Agent = LLM + 工具 + 迴圈，通常再加上 memory。** 和 workflow 的差別是**誰決定流程**：

| | Workflow | Agent |
|---|---|---|
| 流程 | 程式事先寫好 | LLM 依當下的結果決定 |
| 優點 | 可預測、便宜、容易除錯 | 有彈性，能處理事先不知道步驟的任務 |
| 缺點 | 遇到沒設計到的情況就做不了 | 較慢、較貴，錯誤可能一步步累積 |
| 例子 | 收到信 → 分類 → 產生回覆 | 找出測試失敗的原因並修好 |

能用一次 LLM 呼叫或 workflow 解決，就不需要 agent。

## 1.2 Tool calling

**LLM 不會自己執行工具，它只輸出「要呼叫哪個工具、參數是什麼」，由你的程式執行，再把結果傳回去。** 也叫 function calling。

1. 程式把問題和工具定義（名稱、說明、參數格式）送給模型。
2. 模型回傳要呼叫的工具和參數，例如 `get_weather`、`{"city": "台北"}`。
3. 程式檢查參數並執行工具。
4. 程式把結果加進對話，再呼叫一次模型。
5. 模型回答，或繼續呼叫下一個工具。

模型靠名稱和說明來選工具，所以說明要寫清楚**什麼時候該用**。參數是模型產生的，可能有錯，執行前一定要驗證。

應用程式要怎麼用共同的標準連接外部工具，見 [MCP](07-mcp-and-skills.md)。

## 1.3 ReAct

**ReAct = Reasoning + Acting，重複 Thought → Action → Observation，直到能回答。**

- **Thought**：根據目前的資訊，想下一步要做什麼。
- **Action**：呼叫工具。
- **Observation**：工具回傳的結果，成為下一次 Thought 的依據。

**Thought 和 Action 由模型產生，Observation 一定要由程式執行工具後放進去。** 模型自己寫的 Observation 是編出來的，等於沒有查證。所以模型產生完 Action 就要停下來，等程式放入真正的結果。

```text
問題：台北今天需要帶傘嗎？

Thought: 需要知道台北今天的天氣。
Action: get_weather(city="台北")
Observation: 降雨機率 80%

Thought: 降雨機率很高，可以回答了。
Answer: 需要，今天台北的降雨機率是 80%。
```

最常被問的比較：

| | CoT | 只呼叫工具 | ReAct |
|---|---|---|---|
| 推理 | ✓ | ✗ | ✓ |
| 取得外部資訊 | ✗ | ✓ | ✓ |
| 主要問題 | 沒有查證，可能編出內容 | 缺少規劃，不會依結果調整 | 呼叫次數多，較慢、較貴 |

CoT 只在腦中推理；ReAct 邊推理邊查證，能依真實的結果修正下一步。

早期的 ReAct 靠 prompt 規定 `Thought:`、`Action:` 的格式，再由程式解析文字。現在多半直接用模型內建的 tool calling，概念一樣，但格式更穩定。

**Thought 要不要給使用者看**：通常不直接顯示。裡面可能有錯的中間推論或內部資訊，也太長。給使用者看整理過的進度和依據，例如「正在查詢天氣」；完整的 Thought 有提供的話，留在 log 給開發者除錯。

## 1.4 Plan-and-Execute

**先一次列出完整計畫，再照著一步一步執行；ReAct 則是每一步都重新想。**

| | ReAct | Plan-and-Execute |
|---|---|---|
| 適合 | 下一步要看前一步的結果，例如找 bug | 步驟多，但事先大致知道要做什麼，例如寫研究報告 |
| 優點 | 能隨時依結果調整 | 不容易偏離目標；執行可以交給較小的模型，比較省 |
| 缺點 | 每一步都要呼叫模型，任務長了容易繞路 | 計畫一開始就錯，後面會跟著錯 |

實務上常混用：先列計畫，執行中發現不對，再**重新規劃（replan）**。

## 1.5 看程式找問題

**面試可能給一段 agent 迴圈，問哪裡有問題。** 例如：

```python
while True:
    step = call_llm(history)
    if step.action == "finish":
        return step.args["answer"]
    obs = eval(f"{step.action}(**{step.args})")
    history.append(obs)
```

| 問題 | 會怎樣 | 怎麼改 |
|---|---|---|
| 用 `eval` 執行模型的輸出 | **最嚴重**：模型輸出什麼就執行什麼，遇到 prompt injection 等於讓別人在你的機器上跑程式 | 用 dict 對應工具名稱和函式 |
| 沒檢查工具名稱和參數 | 不存在的工具、錯的參數 | 工具用白名單，參數用 schema 驗證，例如 Pydantic |
| 沒有上限 | 模型一直不結束，就無限執行、一直花錢 | 設定步數、時間、費用的上限 |
| 沒有錯誤處理 | 工具失敗一次，整個程式就停掉 | 接住錯誤，把訊息傳回給模型修正 |
| 只記錄結果，沒記錄 action | 模型看不到自己做過什麼，容易重複 | action 和 observation 都加進 history |

改好的版本：

```python
TOOLS = {"search": (SearchArgs, search)}        # 白名單：參數格式、函式

def run(history, max_steps=8):
    for _ in range(max_steps):
        step = call_llm(history)
        history.append({"action": step.action, "args": step.args})
        if step.action == "finish":
            return step.args.get("answer", "")
        if step.action not in TOOLS:
            obs = f"沒有這個工具：{step.action}"
        else:
            schema, func = TOOLS[step.action]
            try:
                args = schema(**step.args)      # Pydantic 驗證參數
                obs = func(**args.model_dump())
            except Exception as e:
                obs = f"執行失敗：{e}"           # 傳回去讓模型修正
        history.append({"observation": obs})
    return "超過步數上限，停止"
```

## 1.6 Agent 常見的問題

| 問題 | 做法 |
|---|---|
| 停不下來，一直重複同樣的動作 | 設定步數、時間、費用的上限 |
| 選錯工具或參數錯誤 | 減少工具數量、寫清楚說明、驗證參數，並把錯誤訊息傳回去讓模型修正 |
| 做了危險的動作 | 只給必要的權限；刪除、付款等動作要先由人確認 |
| 被工具結果裡的惡意指令影響（[prompt injection](05-guardrails-and-prompt-injection.md)） | 把工具結果當成資料，並限制 agent 的權限 |
| 說做完了，其實沒有 | 用程式檢查結果，例如跑測試，不能只聽它說 |
