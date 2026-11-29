---
name: skills-over-mcp
description: 設計、實作、遷移或審查 MCP Skills 擴充功能（SEP-2640、io.modelcontextprotocol/skills）。適用於從 MCP Server 發布遠端 SKILL.md、在 Host 探索及驗證技能、選擇 FastMCP 或 TypeScript SDK，以及審查 manifest、來源隔離、核准和多租戶存取。
---

# Skills over MCP

讓 MCP Server 發布 Agent Skills，並由 Host 按需驗證與載入。Tools 定義可呼叫的操作，Skills 描述何時及如何使用這些操作。遷移時，保留本地專案政策與 Host 權限設定，將需要與 Server 一起更新的工作流程放入遠端技能。

## 1. 確認角色和相容性

- 確認任務涉及 Server 發布、Host 載入，或兩端整合。查看兩端的 MCP 協議修訂版、實際安裝的 SDK 匯出，以及目標 Host 是否支援 Skills。支援一般 Resources 的客戶端仍可能缺少原生技能載入。
- SEP-2640 已定案（Final）。已發布的 Skills 擴充規格為 Beta，以 MCP 2026-07-28 為基線。相容舊版 MCP 的 SDK 可能使用不同的握手與回應欄位，依實際協議版本驗證。
- 實作或審查線路格式時讀 [協議參考](references/protocol-spec.md)。選 SDK、設計授權或準備整合驗收時讀 [實作與資安指引](references/implementation-and-security.md)。

## 2. 發布技能

1. 以具有效 frontmatter 的 `SKILL.md` 為入口，目錄名稱須等於 `name`。把執行時才需要的參考資料放在子目錄，用相對路徑連結。`skill://` 是建議的 URI scheme，例如 `skill://ops/deploy/SKILL.md`。
2. 一起提供 `skills/list`、`skills/get` 和標準 `resources/read`。分頁以整筆 Skill 條目為單位。`skills/get` 須支援呼叫者可讀但未列在清單中的技能。僅在 SDK 和 Server 都能處理技能命名空間下的所有目錄層級時宣告 `directoryRead`。
3. 以同一版快照建立完整 manifest 並提供檔案讀取，對原始位元組計算 `size` 和 SHA-256 `digest`。內容可動態組裝時，優先固定該版的實際位元組，避免列出後再次組裝而產生不同內容。無法公布穩定摘要時使用 `resources: "dynamic"`，並確認目標 Host 的政策是否接受。
4. 在探索、取得條目及每次檔案讀取時檢查實際呼叫者的權限。依身分變動的回應採用 `private` 快取範圍，並驗證私有快取確實隔離身分。

## 3. 載入並驗證

1. 以來源 Server 身分和 `SKILL.md` 的 URI 辨識技能。依 Host 政策處理載入同意，按需讀取主檔和附屬資料。透過一般資源介面讀到的 `SKILL.md` 仍是普通資料，技能啟用由 Host 的載入流程完成。
2. 固定載入時使用的技能條目。每次讀取 manifest 內的檔案都須驗證位元組數與摘要。主檔的完整 frontmatter 也須比對，包含 `dynamic` 條目。驗證失敗時停止使用內容，重新探索當前版本，再依適用的核准規則載入。
3. 持久的個別技能核准綁定來源、技能 URI 及完整的檔案 URI 和 digest 集合。看到集合變更時須重新取得該核准。遠端內容和 metadata 須保留來源，執行本機程式、擴張工具權限或跨 Server 讀取時分別套用 Host 的明確核准。

## 4. 驗證交付

以目標 SDK 與 Host 執行探索、依 URI 取條目、載入主檔及讀取附屬檔的流程。檢查已宣告的選用能力、跨身分與跨來源隔離、更新或完整性驗證失敗時的處理。依 [整合驗收案例](references/implementation-and-security.md#整合驗收) 記錄實測結果及適用版本。
