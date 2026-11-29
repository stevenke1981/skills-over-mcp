# Skills over MCP 協議參考

以 MCP 2026-07-28 為基線。SEP-2640 的狀態為 Final，擴充規格的發布階段為 Beta。較早的 MCP 協議可能由 SDK 提供相容層，應依協商結果測試。技能目錄格式及 frontmatter 由 Agent Skills 規範定義。[Skills Beta 規格](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills) · [SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension) · [Agent Skills 格式](https://agentskills.io/specification)

## 能力與方法

Server 在 `server/discover` 的回應中一併宣告 `capabilities.resources` 和 `capabilities.extensions["io.modelcontextprotocol/skills"]`。Client 確認 Server 支援擴充後，再呼叫 `skills/list` 或 `skills/get`。能力值為 `{}` 時代表未開啟選用的 `directoryRead`。僅在能處理所有技能命名空間下每個目錄層級時設為 `{"directoryRead": true}`。

| 方法 | 參數與回應 |
| --- | --- |
| `skills/list` | 支援 `cursor` 和 `nextCursor`。回傳 `skills` 陣列，每一頁內的 Skill 條目各自完整。允許空或部分清單。 |
| `skills/get` | 以 `params.uri` 指定主檔 URI，回傳 `skill`。可用來找回未列出但可讀的技能，或刷新舊條目。 |
| `resources/read` | 以 `params.uri` 指定檔案。使用基礎 Resources 的 `contents`，注意 `text` 的 UTF-8 位元組及 `blob` 的 base64 解碼結果。 |
| `resources/directory/read` | 宣告 `directoryRead: true` 後可用。以 `params.uri` 指定無尾斜線的目錄，支援 `cursor` 和 `nextCursor`。回傳直接子項目 `resources`，子目錄標記為 `inode/directory`，空目錄回傳空陣列。 |

列出的四個方法都須帶上 2026-07-28 所定義的請求 metadata，成功回應的 `result` 皆有 `resultType: "complete"`、`ttlMs` 和 `cacheScope`。`ttlMs` 是新鮮度提示，`cacheScope` 控制是否可供共享中介快取，內容完整性仍依 manifest 驗證。未知技能、未知資源和無效目錄使用 `-32602`。檔案摘要、大小或 frontmatter 不符屬 Host 驗證失敗。
[基礎協議與 metadata](https://modelcontextprotocol.io/specification/2026-07-28/basic/index#_meta) · [2026-07-28 變更](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

## 條目與位元組範例

- `uri` 指向主檔。URI 中技能目錄的最後一段要與 `frontmatter.name` 相同。`skill://` 的 authority 是命名空間的一段，交由原 MCP Server 解析。
- `frontmatter` 應原樣映射全部 YAML 欄位及值。`name` 和 `description` 為必填，驗證時也要比對任何選填欄位。
- `resources` 為必填，值為完整陣列或字串 `"dynamic"`。陣列須含主檔及全部附屬檔，每個 URI 只出現一次，且須位於技能目錄內。巢狀技能的檔案同樣列入上層技能的 manifest。`size` 以原始位元組計算，`digest` 格式為 `sha256:` 加 64 個小寫十六進位字元。
- Server 應將每個技能控制在 512 個檔案及 16 MiB 以內，符合規格的 Host 須支援到這兩個界線。無法公布穩定摘要時 `resources` 必須為 `"dynamic"`。Host 可拒載，接受時仍須核對 frontmatter，並按實際讀取的內容套用總容量上限。

以下是 `skills/list` 請求，可在有下一頁時把 `nextCursor` 原樣放入 `params.cursor`。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "skills/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": { "name": "example-host", "version": "1.0.0" }
    }
  }
}
```

下列回應採公開且不依身分改變的範例目錄。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "skills": [
      {
        "uri": "skill://code-review/SKILL.md",
        "frontmatter": {
          "name": "code-review",
          "description": "Review code with a checklist."
        },
        "resources": [
          {
            "uri": "skill://code-review/SKILL.md",
            "digest": "sha256:2f7ad31a19cf6ee6f628b10ee86d30a287ced73043508504ed20dbb21acb780f",
            "size": 132
          },
          {
            "uri": "skill://code-review/references/checklist.md",
            "digest": "sha256:772781738ef587964fa7134c54d4c650707d4581ee6aa0980f9a14628c528fac",
            "size": 44
          }
        ]
      }
    ],
    "ttlMs": 300000,
    "cacheScope": "public"
  }
}
```

以下對照表供驗算。將每個 JSON 字串解碼為 UTF-8 位元組，保留 LF 和最後一個換行，省略 BOM。實際的 `resources/read` 將對應字串放在該 URI 的 `contents[].text` 中。

```json
{
  "skill://code-review/SKILL.md": "---\nname: code-review\ndescription: Review code with a checklist.\n---\n\n# Code review\n\nRead [the checklist](references/checklist.md).\n",
  "skill://code-review/references/checklist.md": "# Checklist\n\n- Check the intended behavior.\n"
}
```

## Host 驗證順序

1. 以 `skills/list` 或 `skills/get` 取得條目，記錄原始 Server 身分及技能 URI。先驗證條目，`resources` 缺失、為 `null` 或型別不符時須拒載。依 Host 政策處理載入同意或使用者預覽。連線、列出或核准階段遵守按需讀取，避免預先下載技能。
2. 透過 Host 的技能載入入口取得 `SKILL.md`。若有 manifest，核對原始位元組數與 SHA-256。無論是否為 `dynamic`，都須解析並逐欄比對完整 frontmatter。載入模型 context 時標上來源。
3. 從主檔進入模型 context 到它離開為止，至少保留當初載入的條目。附屬檔按需讀取，相對路徑以技能根目錄解析。若有 manifest，只能使用條目已列出的 URI，並逐一驗證。目錄清單可以反映目前的 Server 狀態，不能擴充當前持有的 manifest。
4. 檔案缺失或驗證失敗時，拒用內容，以 `skills/get` 或重新列出來刷新。若 URI/digest 集合有變，既有的持久核准失效，須先取得新核准。`dynamic` 無法建立與內容綁定的持久核准。

附屬資料內若有巢狀 `SKILL.md`，一般讀取只提供 Markdown。獨立啟用巢狀技能時須重新取得該技能的明確同意。
