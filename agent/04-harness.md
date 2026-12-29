# 第 4 章 Harness

> Harness 是**包在 LLM 外面、讓它能當 agent 工作的那層程式**：執行迴圈、呼叫工具、管理 context、控制權限、檢查結果。簡單記：**Agent = Model + Harness**。

## 4.1 Harness 做什麼

**模型只負責決定下一步，其他事情都由 harness 處理。** Claude Code、Codex 這類 coding agent，就是模型加上一套 harness。

| 功能 | 說明 |
|---|---|
| Agent loop | 呼叫模型、執行工具、把結果傳回去，直到完成或達到上限 |
| 工具 | 提供工具、檢查參數、處理錯誤和逾時 |
| Context 管理 | 決定放什麼、快滿時壓縮（見 [Context engineering](03-context-engineering.md)） |
| 狀態與 memory | 保存進度，中斷後能接著做 |
| 權限與 sandbox | 限制能做什麼，危險的動作先問人 |
| 驗證 | 跑測試、檢查輸出格式，不通過就讓模型修正 |
| Observability | 記錄每一步的輸入、輸出、費用，方便除錯 |

最簡單的 agent loop：

```text
messages = [system prompt, 使用者的任務]
重複，最多 N 步：
    回應 = 呼叫模型(messages, 工具定義)
    把回應加進 messages
    如果沒有要呼叫工具：結束
    檢查權限 → 執行工具 → 把結果加進 messages
```

## 4.2 為什麼重要

**同一個模型，換一套 harness，表現可能差很多。** Agent 失敗不一定是模型不夠強，也可能是工具說明不清楚、context 太亂、沒有驗證。

三個常被放在一起問的詞，範圍由小到大：

| | 在處理什麼 |
|---|---|
| Prompt engineering | 指令怎麼寫 |
| Context engineering | 模型每一步看到什麼 |
| Harness engineering | 模型外面的整個系統：工具、權限、驗證、流程，也包含 context 管理 |

## 4.3 用 prompt 要求，還是用 harness 強制

**Prompt 是請模型遵守，模型可能沒做到；harness 是用程式執行，一定會發生。不能出錯的規則要放在 harness。**

| 需求 | 只寫在 prompt | 放在 harness |
|---|---|---|
| 不能刪除正式資料 | 「請不要刪除資料」 | 不給刪除權限 |
| 完成前要跑測試 | 「記得跑測試」 | 結束前自動跑，沒過就退回去繼續 |
| 不能花太多錢 | 「請節省使用」 | 設定步數和費用上限 |

**Middleware / hook** 是實際做到強制的常見方法：在 agent loop 的固定時間點插入自己的程式，不用改 loop 本身。概念來自 web 後端的 middleware，各框架叫法不同（middleware、hook、callback），意思相近。

| 插入的時間點 | 常見用途 |
|---|---|
| 呼叫模型前 | 遮蔽個資、context 快滿時做摘要 |
| 呼叫模型後 | 檢查輸出的內容和格式 |
| 執行工具前 | 檢查權限和參數，攔下危險動作或先問人 |
| 執行工具後 | 縮短太長的結果、記錄 log |
| 結束前 | 跑測試，沒過就退回去繼續 |

最常見的錯：相信 agent 說「做完了」。要看實際的結果，例如測試有沒有通過、檔案有沒有產生，而不是看它怎麼說。

## 4.4 長任務怎麼撐下去

任務長到一個 context window 放不下時：

- **拆成小項目**：列出清單和完成條件，一次做一項，避免想一次做完，或太早說做完了。
- **進度存在外面**：寫進檔案或 git，換到新的 context window 後先讀進度，再接著做。
- **每一項做完就驗證**：早點發現錯誤，不要累積到最後。
