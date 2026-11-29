# skills-over-mcp

An Agent Skill (instructions for coding agents) on publishing, loading and securing Agent Skills over MCP (SEP-2640, `io.modelcontextprotocol/skills`). 這是一份給程式碼代理使用的 Agent Skill，說明如何透過 MCP 發布、載入並驗證技能。

MCP 2026-07-28 · SEP-2640 Final · Skills 擴充規格 Beta · 最後查證 2026-11-30

## 這是什麼

Tools 定義可呼叫的操作，Skills 描述何時與如何使用這些操作。本倉庫是一個 Agent Skill，內容是給代理讀的指引，不是函式庫或 Server。

## 適用情境 / 不適用

適用：

- MCP Server 發布遠端 `SKILL.md`
- Host 探索、載入並驗證遠端技能
- 在 FastMCP 與 TypeScript SDK 之間選擇
- 審查 manifest、來源隔離、核准與多租戶存取

不適用：撰寫一般本機 `SKILL.md`，或與技能無關的 MCP Tools 開發。

## 安裝

Claude Code（個人層級）：

```bash
git clone https://github.com/stevenke1981/skills-over-mcp ~/.claude/skills/skills-over-mcp
```

Windows 目標路徑：`%USERPROFILE%\.claude\skills\skills-over-mcp`。專案層級改放 `.claude/skills/skills-over-mcp`。其他支援 Agent Skills 格式的代理，把整個資料夾複製到其技能目錄即可。

資料夾名稱須維持 `skills-over-mcp`，必須等於 `SKILL.md` frontmatter 的 `name`。本 README 不屬於技能內容，載入器會忽略，留著無害。

## 使用方式

- 「幫我讓這個 MCP Server 發布 skills/ 目錄裡的技能。」
- 「Review our Skills over MCP manifest and approval flow for security issues.」
- 「我的 Host 要載入遠端技能，要怎麼驗證 digest？」
- 「Should I use FastMCP or the TypeScript SDK to serve skills?」

Claude Code 中可明確呼叫：`/skills-over-mcp`

## 內容結構

```text
skills-over-mcp/
├── SKILL.md                                  # 入口：角色、發布、載入驗證、驗收流程
├── README.md                                 # 本檔：安裝與說明
├── LICENSE                                   # MIT 授權
└── references/
    ├── protocol-spec.md                      # 線路格式、manifest、驗證規則
    ├── implementation-and-security.md        # SDK 選擇、授權、資安與整合驗收
    └── quickstart.md                         # TypeScript／FastMCP 最小範例與 digest 自我檢查
```

## 版本與查證

- 基線：MCP 2026-07-28、SEP-2640 Final、Skills 擴充規格 Beta。
- SDK：TypeScript SDK 2.4.0；FastMCP 4.2.x（以 4.2.0 查證並與 4.2.6 對照）。
- 查證日期：2026-11-30。

Beta 規格與實驗性 SDK API 可能變動。重新查證時，對照下列來源的最新版本與發布說明，並以實際安裝的套件匯出為準。

## 驗證

Agent Skills 參考工具 `skills-ref`（[agentskills/agentskills](https://github.com/agentskills/agentskills) 的 `skills-ref` 目錄）。該工具自述僅供示範，不建議用於正式環境。依其 README，在該目錄內建立虛擬環境後 `pip install -e .`（或 `uv sync`），然後執行：

```bash
skills-ref validate path/to/skills-over-mcp
```

手動檢查清單：

- [ ] frontmatter 有 `name`（等於資料夾名）與 `description`
- [ ] 目錄名稱為 `skills-over-mcp`
- [ ] `SKILL.md` 與 `references/` 內的相對連結都能開啟
- [ ] 參考檔中的版本與日期與本 README 一致

## 來源

- [Skills Beta 規格](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills)
- [SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension)
- [MCP 2026-07-28 變更](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [Agent Skills 格式](https://agentskills.io/specification)
- [TypeScript SDK 2.4.0 發布說明](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.4.0) · [Server 指南](https://ts.sdk.modelcontextprotocol.io/v2/servers/skills.html) · [Client 指南](https://ts.sdk.modelcontextprotocol.io/v2/clients/skills.html)
- [FastMCP 4.2.0 發布說明](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.0) · [4.2.6 發布說明](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.6) · [技能文件](https://github.com/PrefectHQ/fastmcp/blob/v4.2.0/docs/servers/skills.mdx)
- [MCP 擴充客戶端矩陣](https://modelcontextprotocol.io/extensions/client-matrix) · [SDK 實作追蹤](https://github.com/modelcontextprotocol/ext-skills/blob/main/docs/implementations.md)

## 回報問題

若發現內容已過時或有誤，請開 GitHub issue，並附上 SDK 版本與協定修訂版。

## 授權

[MIT](LICENSE)
