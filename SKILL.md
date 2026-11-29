---
name: skills-over-mcp
description: 設計、實作、遷移或審查 MCP Skills 擴充功能（Skills over MCP、SEP-2640、io.modelcontextprotocol/skills）。適用於從 MCP Server 發布遠端 SKILL.md（skills/list、skills/get、skill:// URI、manifest digest）、在 Host 探索、驗證與核准遠端技能、選擇 FastMCP 或 TypeScript SDK，以及審查來源隔離與多租戶存取。Use when serving or loading Agent Skills over MCP. 不適用於撰寫一般本地 SKILL.md 或與 Skills 無關的 MCP Tools 開發。
license: MIT
metadata:
  version: "1.2"
  verified: "2026-11-30"
---

# Skills over MCP

讓 MCP Server 發布 Agent Skills，並由 Host 按需驗證與載入。Tools 定義可呼叫的操作，Skills 描述何時及如何使用這些操作。遷移時，保留本地專案政策與 Host 權限設定，將需要與 Server 一起更新的工作流程放入遠端技能。

## 1. 確認角色和相容性

- 先判斷任務屬於哪一端，再讀對應資料：
  - **Server 發布**：讀本文第 2 節與 [快速範例](references/quickstart.md)。
  - **Host 載入**：讀本文第 3 節與 [Host 驗證順序](references/protocol-spec.md#host-驗證順序)。
  - **審查**：讀 [信任邊界](references/implementation-and-security.md#發布與載入的信任邊界) 與 [整合驗收](references/implementation-and-security.md#整合驗收)。
- 查看兩端的 MCP 協定修訂版、實際安裝的 SDK 匯出，以及目標 Host 是否支援 Skills。支援一般 Resources 的客戶端仍可能缺少原生技能載入。
- SEP-2640 已定案（Final），Skills 擴充規格為 Beta，以 MCP 2026-07-28 為基線。相容舊版 MCP 的 SDK 可能使用不同的握手與回應欄位，依協商結果驗證。
- 本文的 SDK 細節於 2026-11-30 以 TypeScript SDK 2.4.0、FastMCP 4.2.x 查證。目標版本較新時，先核對發布說明。
- 實作或審查線路格式時讀 [協定參考](references/protocol-spec.md)。選 SDK、設計授權或準備整合驗收時讀 [實作與資安指引](references/implementation-and-security.md)。

## 2. 發布技能

1. 以具有效 frontmatter 的 `SKILL.md` 作為主檔，技能目錄名稱須等於 `name`。執行時才需要的附屬檔放在子目錄，用相對路徑連結。建議使用 `skill://` URI，例如 `skill://ops/deploy/SKILL.md`。
2. 同時提供 `skills/list`、`skills/get` 和標準 `resources/read`。
   - 分頁以整筆技能條目為單位。
   - `skills/get` 須能取得呼叫者可讀但未列在清單中的技能。
   - 僅在能處理技能命名空間下每個目錄層級時宣告 `directoryRead`。
3. 以同一版快照建立完整檔案清單（manifest）並供應檔案，對原始位元組計算 `size` 和 SHA-256 `digest`。
   - 內容為動態組裝時，固定該版的實際位元組，避免列出後重新組裝出不同內容。
   - 無法公布穩定摘要時使用 `resources: "dynamic"`，並確認目標 Host 的政策接受它。
4. 在探索、取得條目及每次讀檔時檢查實際呼叫者的權限。依身分變動的回應使用 `cacheScope: "private"`。

## 3. 載入並驗證

1. 以來源 Server 身分和主檔 URI 辨識技能。依 Host 政策處理載入同意，按需讀取主檔和附屬檔。透過一般資源介面讀到的 `SKILL.md` 只是普通資料，技能啟用由 Host 的載入流程完成。
2. 固定載入時使用的技能條目。每次讀取 manifest 內的檔案都驗證位元組數與摘要，並逐欄比對主檔的完整 frontmatter，`dynamic` 條目也一樣。驗證失敗時停止使用內容，重新探索後再依核准規則載入。
3. 持久核准綁定來源、技能 URI 及完整的 URI/digest 集合，集合變更時須重新核准。遠端內容須保留來源標示。執行本機程式、擴張工具權限或跨 Server 讀取，各自需要 Host 的明確核准。

## 4. 驗證交付

以目標 SDK 與 Host 執行探索、依 URI 取條目、載入主檔及讀取附屬檔的流程。檢查已宣告的選用能力、跨身分與跨來源隔離，以及更新或驗證失敗時的處理。遇到錯誤時對照 [常見失敗與處置](references/protocol-spec.md#常見失敗與處置)。依 [整合驗收案例](references/implementation-and-security.md#整合驗收) 記錄實測結果及適用版本。
