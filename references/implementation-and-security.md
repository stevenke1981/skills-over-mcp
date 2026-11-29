# Skills over MCP 實作與資安指引

## 選擇 SDK

先確認目標 Host 的擴充支援、協商後的協定版本和套件實際匯出。SDK 能讀檔或驗證摘要時，仍需由 Host 實作啟用、來源標示、核准與工具權限。[MCP 擴充客戶端矩陣](https://modelcontextprotocol.io/extensions/client-matrix) · [SDK 實作追蹤](https://github.com/modelcontextprotocol/ext-skills/blob/main/docs/implementations.md)

### TypeScript SDK 2.4.0

- 伺服器目錄用 `@modelcontextprotocol/server/ext/skills/node` 的 `loadSkills(parentDirectory)`，其下每個含 `SKILL.md` 的目錄是一項技能。以 `skills.attach(mcp)` 掛到 `McpServer`。`attach` 屬實驗性 API，次要版本可能變動。程式化供應可從 `@modelcontextprotocol/server/ext/skills` 使用 `SkillsExtension` 與 `SkillSource`。
- 客戶端從 `@modelcontextprotocol/client/ext/skills` 匯入 `SkillsClient`，先探索或直接取得條目，再按需讀取主檔和附屬檔。從只依賴 `@modelcontextprotocol/sdk` 的 v1 專案遷移時，先處理 v2 的套件拆分。
- 此版 SDK 支援目錄讀取，也相容 2025-11-25。`Client` 未設定時採用舊版 `initialize` 握手。驗證 2026-07-28 時，HTTP 端用 `createMcpHandler`，Client 設定 `versionNegotiation: { mode: { pin: "2026-07-28" } }`，可避免測試意外走到舊版。固定版本不會退回舊版，連到僅支援 2025 版的 Server 會失敗。若需要在實際部署中探索兩種版本，可使用 `mode: "auto"`。

[2.4.0 發布說明](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.4.0) · [TypeScript Server 指南](https://ts.sdk.modelcontextprotocol.io/v2/servers/skills.html) · [TypeScript Client 指南](https://ts.sdk.modelcontextprotocol.io/v2/clients/skills.html) · [協定版本設定](https://ts.sdk.modelcontextprotocol.io/v2/protocol-versions.html)

### FastMCP 4.2.x

以 4.2.0 查證，並與 4.2.6 對照，Skills API 相同。4.1 的 Skills API 已棄用，預計在 4.3 移除。

- 從 `fastmcp.skills.provider` 選擇 `SkillsDirectoryProvider`、`SkillCatalogProvider` 或 `SkillManifestProvider`。目錄 Provider 接受技能目錄的上層路徑。Catalog Provider 可覆寫 `load_skills()`。Manifest Provider 以 `load_manifests()` 提供目錄，並以 `read_file()` 在讀取時取得對應版本的位元組。
- FastMCP 4.2 的 Skills 支援為實驗性。在協商到 Skills 擴充時提供 `skills/list`、`skills/get` 與標準資源讀取。自訂 `ProxyClient` 工廠時須設 `mode="auto"`，直接建構的 `ProxyClient` 預設走舊版握手。此版未實作 `directoryRead`。若只需查看已載入版本的檔案樹，可從持有的完整 manifest 推導。若需求是即時查詢目錄，選擇已實作目錄讀取的 SDK。
- 從 `fastmcp.skills` 匯入的 `SkillsClientExtension` 可探索技能。`Client.read_skill()` 是整包匯入輔助函式，會下載並以 size 與 SHA-256 驗證所有檔案，在擴充不可用時可退回 FastMCP 專用的 `_manifest` 資源。若目標是原生 Host 的惰性載入與核准流程，應按檔讀取必需內容，並遵循 Beta 規格的 Host 行為。

[4.2.0 發布說明](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.0) · [4.2.6 發布說明](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.6) · [FastMCP 4.2.0 技能文件](https://github.com/PrefectHQ/fastmcp/blob/v4.2.0/docs/servers/skills.mdx)

## 發布與載入的信任邊界

- **存取控制**。`skills/list` 和 `skills/get` 僅公開該呼叫者可完整讀取的技能。`resources/read` 與已宣告的目錄讀取也各自授權，讓直接 URI 與分頁續查遵守同一身分及租戶界線。依身分變動的回應使用 `cacheScope: "private"`。共享代理與 Host 都須驗證各自的快取隔離。
- **版本一致性**。靜態檔案由同一版本的快照產生 manifest 並供應。依狀態組裝資料時，優先存下確定的位元組，或經驗證後使用固定序列化與不可變資料來源。每次發布以目標 Host 測試刷新。摘要只能證明內容和 manifest 一致，來源信任由 Host 或組織政策決定。
- **來源隔離**。Host 在模型 context 標明原始 Server，使用 Host 指派的標籤呈現來源與消歧。目錄、快取、路徑、核准及模型可呼叫的讀取介面都要保留 Server 身分與 URI。預設將讀取鎖在原 Server。跨 Server 讀取須每次明確核准，核准提示要具名兩個來源。
- **權限分離**。遠端技能屬不可信的模型輸入。一般載入依 Host 政策決定是否核准。MCP 來源技能的 `allowed-tools` 必須忽略，除非使用者已對該技能明確核准該項授權。hooks、腳本，以及技能內文要求模型執行的本機程式或命令，都須取得該技能的明確核准。透過父技能讀到巢狀技能的內容時，依一般附屬資料處理。
- **快取完整性**。磁碟快取使用只有 Host 可寫、內容不原地修改的目錄，或在每次使用前依 manifest 重算摘要。快取避開本地技能的自動探索路徑，重啟或來源中斷後仍保留遠端身分與執行限制。

[Skills Beta 的資安要求](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills#security-considerations)

## 搭配其他 MCP 能力

需要長時作業、使用者輸入或上傳檔案時，分別確認兩端對 Tasks、Elicitation 或檔案上傳相關擴充的支援。MCP 2026-07-28 把 Tasks 改為獨立擴充，Elicitation 則經由 `input_required` 和原請求重試取得輸入。若用於高風險操作，仍由執行方檢查權限、同意範圍及重試時的副作用。[MCP 2026-07-28 變更](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [MCP 擴充目錄](https://modelcontextprotocol.io/extensions/overview)

## 整合驗收

以測試技能、測試身分和目標 SDK 執行。記錄 SDK 版本、協商後的協定、能力宣告及每一項實際結果。

| 測試 | 預期結果 |
| --- | --- |
| 探索與讀取 | 由 `skills/list` 取得完整條目，直接以 `skills/get` 解析已知但未列出的 URI。Host 載入時才取主檔，需要時才取附屬檔。主檔和附屬檔均依 manifest 驗證。 |
| 條目驗證 | `resources` 缺失或型別不符時，Host 在讀取主檔前拒絕該條目。 |
| 發布更新 | 以測試版本更動附屬檔。持有舊條目的 Host 拒用與該條目不符的內容，刷新後依核准規則載入。已核准的 URI/digest 集合變動時須重新核准。 |
| 動態技能 | Host 可依政策拒載。若接受，檢查主檔 frontmatter、累計容量，以及先前的持久核准不適用。 |
| 選用目錄讀取 | 只對已宣告此能力的 Server 測試。驗證直接子項目、分頁、空目錄及目錄新檔不會自動加入持有的 manifest。 |
| 來源與租戶 | 以兩個測試身分核對清單、直接查詢、讀檔及快取隔離。不同 Server 發布同 URI 時，Host 仍保留各自來源、內容與核准。 |
