# 第 7 章 MCP 與 Skill

> **MCP 讓 agent 連得到外部的工具和資料；Skill 教 agent 怎麼把一件事做好。** 兩者互補：MCP 給能力，Skill 給做法。

## 7.1 MCP 解決什麼問題

**MCP（Model Context Protocol）是 AI 應用連接外部工具和資料的開放標準。工具只要做成一個 MCP server，支援 MCP 的應用都能用。**

M 個應用要接 N 個工具，各自串接要寫 M × N 套；有了共同標準，只要 M + N 套。常見的比喻是 AI 應用的 USB-C。

| 角色 | 是什麼 | 例子 |
|---|---|---|
| **Host** | 使用者操作的 AI 應用 | Claude Code、VS Code |
| **Client** | Host 裡負責連線的元件，**一個 client 對應一個 server** | 由 host 建立 |
| **Server** | 提供工具和資料的程式 | GitHub、資料庫的 MCP server |

**LLM 不會直接連到 MCP server**：host 向 server 取得工具清單，連同問題交給模型；模型決定要用哪個工具，再由 host 透過 client 呼叫。

## 7.2 MCP server 提供什麼

| 種類 | 是什麼 | 例子 |
|---|---|---|
| **Tools** | 可以執行的動作 | 查資料庫、建立 issue |
| **Resources** | 可以讀取的資料 | 檔案內容、資料庫的 schema |
| **Prompts** | 可以重複使用的 prompt 範本 | 固定格式的 code review 指令 |

連線方式有兩種：

- **stdio**：server 在自己的電腦上執行，適合本機工具。
- **Streamable HTTP**：server 在遠端，可以同時服務很多人，需要處理登入和權限。

最常被問：**和 tool calling 差在哪？** Tool calling 是模型**表達要用哪個工具**的方式，MCP 是應用程式**取得和執行工具**的標準。只有一個應用、幾個自己寫的函式時，直接用 tool calling 就好，不需要 MCP。

## 7.3 Skill

**Skill 是一個資料夾，裡面的 `SKILL.md` 寫著某種任務該怎麼做，agent 判斷需要時才讀進來。** 也可以附上程式和參考文件。

```text
weekly-report/
├── SKILL.md        名稱、說明、步驟
├── template.md     報告範本
└── scripts/
    └── stats.py    計算數字的程式
```

核心設計是 **progressive disclosure（逐步載入）**，所以裝很多個 skill 也不會塞滿 context window：

| 什麼時候載入 | 內容 |
|---|---|
| 一開始就載入 | 只有名稱和說明 |
| 判斷需要這個 skill | `SKILL.md` 的完整內容 |
| 執行到那一步 | 附帶的文件；程式直接執行，只有**輸出**進入 context |

- **說明（description）最重要**：agent 靠它判斷要不要用，所以要寫清楚**做什麼、什麼時候用**。Skill 沒被用到，通常先檢查這裡。
- **固定的步驟寫成程式**：計算、轉檔交給程式，比讓模型每次重新產生更穩定，也更省 token。

Skill 由 Anthropic 提出，後來成為開放標準，其他 agent 工具也能使用。

## 7.4 怎麼選

| | Prompt | Skill | MCP |
|---|---|---|---|
| 提供什麼 | 這次的指令 | 做事的方法 | 外部的工具和資料 |
| 例子 | 「用三句話摘要」 | 公司週報的格式和步驟 | 讀取 Jira 的任務 |
| 什麼時候載入 | 每次 | 需要時 | 工具定義常在一開始就載入 |
| 需要架 server | ✗ | ✗ | ✓ |

- **每次都要遵守的規則**放 system prompt。
- **常常重複說明的做法**做成 skill。
- **要連到外部系統**用 MCP。

三者可以一起用：做週報時，MCP 從 Jira 讀取任務，skill 規定怎麼整理成公司的格式。

## 7.5 常見的問題

- **工具太多**：每個 MCP 工具的定義都會佔 context，也讓模型更容易選錯。只開需要的，或改成用搜尋找到工具後才載入。
- **安全**：MCP server 和 skill 都像安裝軟體，可能藏有惡意指令或程式。只用可信的來源，先看過內容，並給最小權限。
- **MCP 回傳的內容不能直接相信**：裡面可能有 [prompt injection](05-guardrails-and-prompt-injection.md)。
