# Skills over MCP 快速範例

以 TypeScript SDK 2.4.0 與 FastMCP 4.2.x（以 4.2.0 查證並與 4.2.6 對照）於 2026-11-30 查證；API 屬 Beta／實驗性，升級前先核對發布說明。

## TypeScript Server

`attach` 為實驗性 API，接線方式可能在次要版本變動。[指南](https://ts.sdk.modelcontextprotocol.io/v2/servers/skills.html)

```text
skills/
├── git-workflow/
│   ├── SKILL.md
│   └── references/REVIEW.md      # 附屬檔
└── acme/billing/refunds/
    └── SKILL.md                  # 只有含 SKILL.md 的資料夾才是技能
```

```ts
import { McpServer, createMcpHandler } from '@modelcontextprotocol/server';
import { loadSkills } from '@modelcontextprotocol/server/ext/skills/node';

const skills = await loadSkills('./skills', {
    onWarning: ({ path, message }) => console.error(`skills: ${path}: ${message}`)
});
console.log(skills.entries.map(s => s.uri).join('\n')); // skill://git-workflow/SKILL.md ...

// 每個請求建立 McpServer 時各自 attach（HTTP）
const handler = createMcpHandler(() => {
    const mcp = new McpServer({ name: 'team-skills', version: '1.0.0' });
    skills.attach(mcp);
    return mcp;
});

// 熱重載：const changes = await skills.reload();
// if (changes.listChanged) handler.notify.resourcesChanged();
```

## TypeScript Client（Host 端）

[指南](https://ts.sdk.modelcontextprotocol.io/v2/clients/skills.html) · [協定版本](https://ts.sdk.modelcontextprotocol.io/v2/protocol-versions.html)

```ts
import { Client, StreamableHTTPClientTransport } from '@modelcontextprotocol/client';
import { SkillsClient, SkillVerificationError } from '@modelcontextprotocol/client/ext/skills';

const client = new Client(
    { name: 'my-host', version: '1.0.0' },
    { versionNegotiation: { mode: { pin: '2026-07-28' } } } // 不符時 connect() 拒絕，不退回 initialize
);
await client.connect(new StreamableHTTPClientTransport(new URL('http://localhost:4000/mcp')));

const skills = new SkillsClient(client); // 可加 { skipInvalid: true }，list() 另回傳 invalid
const { skills: entries } = await skills.list();           // 只列 metadata，不讀檔
// Host 在此：依政策處理載入同意、記錄來源 Server，再決定是否載入

const git = entries.find(e => e.frontmatter.name === 'git-workflow')!;
// （或依 URI：const { skill } = await skills.get('skill://git-workflow/SKILL.md');）
try {
    const main = await skills.read(git);                          // 主檔；SDK 驗證 size/digest/frontmatter
    console.log(main.verified, main.frontmatter);
    const ref = await skills.read(git, 'references/REVIEW.md');   // 附屬檔，按需讀取
    console.log(ref.text);
} catch (error) {
    if (!(error instanceof SkillVerificationError)) throw error;
    // reason: 'unlisted' | 'size' | 'digest' | 'frontmatter'；另有 uri、differences
    // 丟棄該檔；主檔失敗則不載入技能，重新探索後再依核准規則處理
    console.error(error.reason, error.uri, error.differences);
}
```

SDK 負責：列出、取條目、讀檔與位元組／摘要／frontmatter 驗證。Host 仍須自行處理：載入同意與核准（綁定來源、技能 URI、檔案 URI 與 digest 集合）、來源標示、依 `SKILL_LIMITS`（512 檔、16 MiB）套用容量上限、工具權限，以及本機執行或跨 Server 讀取的明確核准。

## FastMCP Server

FastMCP 對 Skills 的支援為實驗性，且未實作 `directoryRead`。4.1 的舊 API 已棄用並預計於 4.3 移除，勿使用 `experimental_skills=True`。4.2.6 文件另新增 `ResourcesAsTools` transform，供僅支援 Tools 的客戶端使用（未於此驗證用法）。[4.2.0 文件](https://github.com/PrefectHQ/fastmcp/blob/v4.2.0/docs/servers/skills.mdx)

```python
from pathlib import Path
from fastmcp import FastMCP
from fastmcp.skills.provider import SkillsDirectoryProvider

root = Path("./skills")
mcp = FastMCP("Team Skills", providers=[SkillsDirectoryProvider(root)])
# 預設啟動時讀一次；reload=True 則每次請求重讀
```

## 線路格式自我檢查

```python
import hashlib, sys
data = open(sys.argv[1], "rb").read()          # 原始位元組，不做換行或編碼正規化
print(len(data), "sha256:" + hashlib.sha256(data).hexdigest())
```

比對 manifest 該檔的 `size`（位元組數）與 `digest`。
