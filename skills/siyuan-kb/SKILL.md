---
name: siyuan-kb
description: Read, write, search, organize, and maintain a local SiYuan Note (思源笔记) knowledge base via the local kernel API. Use whenever the user mentions 思源, 思源笔记, SiYuan, 知识库, saving notes or troubleshooting steps into their knowledge base, searching or querying existing notes, updating documents, or organizing topics, tags, Callouts, Mermaid diagrams, block references, and SQL embed blocks.
---
# siyuan-kb

Manage a local SiYuan Note (思源笔记) knowledge base with native SiYuan formatting (SFMD), structured document attributes, API version self-verification, and pre-flight safety checks before destructive operations.

## When to Use

- Save conversation conclusions, technical configs, or troubleshooting logs into SiYuan Note.
- Search, read, or synthesize existing notes via full-text or SQL queries.
- Update, append to, rename, or reorganize existing documents and topics.
- Enhance notes with SiYuan-native features (icons, aliases, bookmarks, tags, Callouts, Mermaid diagrams, block references, and SQL embed blocks).

## Connection and Execution

- Connect to the local SiYuan Kernel on `127.0.0.1:6806` via the local shell using Node.js `node:http` (`http.request({ hostname: '127.0.0.1', port: 6806, path, method: 'POST' })`).
- Avoid literal `http://` URLs in shell command strings where tool URL policies may block them.
- Load the API token dynamically from the user environment variable `SIYUAN_TOKEN` (on Windows PowerShell, fall back to `[Environment]::GetEnvironmentVariable('SIYUAN_TOKEN', 'User')` if the shell did not inherit it):

```powershell
$env:SIYUAN_TOKEN = [Environment]::GetEnvironmentVariable('SIYUAN_TOKEN', 'User')
```

- Never hardcode or print the plaintext token in scripts, notes, or chat responses.
- When writing UTF-8 or multi-line Markdown from PowerShell, write the Markdown to a temporary UTF-8 (no BOM) file with `[System.IO.File]::WriteAllText($tmp, $md, [System.Text.UTF8Encoding]::new($false))`, read it in Node.js, send it to the API, and remove the temp file afterward. This prevents quote mangling and encoding corruption.

## Knowledge Base Structure

- Follow the user's existing notebook hierarchy, organizing strictly by ownership: `/System-or-Platform/Software-or-Plugin/Subtopic` (for example, `/Platform/App-Name/Feature`).
- Keep child document titles ultra-short and path-scoped; avoid repeating parent context or filler words when the path already provides it.
- Treat parent/topic documents as **hub pages** (concise system/topic overview + clickable `((child-doc-id "Title"))` navigation list), not empty folders. Whenever adding a new child document, keep the parent hub page's navigation list in sync.
- Never overwrite a custom icon already set on an existing document.
- Do not introduce numbered folder taxonomies or inbox rituals unless explicitly requested.
- Before creating a new topic or document, query existing notebooks and document paths (`lsNotebooks` + `SELECT box, hpath, content FROM blocks WHERE type='d'`) so new notes land in the right place without duplicates.

## SiYuan-Native Formatting (SFMD)

Use native SiYuan features whenever they improve scannability or retrieval:

- **Memo / Cheat-Sheet Default for Familiar Tools**: When documenting tools the user already operates, prefer concise memo/cheat-sheet layout (key paths/ports, copy-paste configs/rules, critical gotchas in Callouts, quick commands) over beginner tutorials.
- **Document Attributes (`setBlockAttrs`)**: Set `icon` (Unicode emoji hex, e.g., `1f510` for security, `1f310` for networking, only when no custom icon is set), `alias` (comma-separated search aliases so `Ctrl+P` finds the note by short keywords), `bookmark` (e.g., `Reference`, `Memo`), and `custom-*` metadata (e.g., `custom-category`, `custom-verified`).
- **Tags**: Wrap tags with `#` on both sides with surrounding spaces (for example, `#Topic# #Guide# #Troubleshooting#`).
- **Native Callouts**: Use GitHub/Obsidian-style Callout blocks (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`) for warnings, caveats, and prerequisites.
- **Mermaid Diagrams**: Use fenced `mermaid` blocks for topologies, architecture flows, and troubleshooting decision trees. Quote node labels containing parentheses, brackets, or colons.
- **Block References**: Link specific blocks across documents with `((block-id "anchor text"))` instead of duplicating facts.
- **SQL Embed Blocks**: On topic overview pages, optionally use `{{SELECT * FROM blocks WHERE ...}}` to dynamically surface related notes (such as all notes matching a specific tag under a topic).

## Core Kernel API Endpoints

All endpoints accept `POST` with JSON body and header `Authorization: Token <SIYUAN_TOKEN>`:

| Purpose | Endpoint | Key Payload Fields |
| :--- | :--- | :--- |
| Check kernel version | `/api/system/version` | `{}` |
| List notebooks | `/api/notebook/lsNotebooks` | `{}` |
| Query blocks (read-only) | `/api/query/sql` | `{ "stmt": "SELECT ..." }` |
| Export document Markdown | `/api/export/exportMdContent` | `{ "id": "<doc_id>" }` |
| Create document from Markdown | `/api/filetree/createDocWithMd` | `{ "notebook": "<box_id>", "path": "/Topic/Title", "markdown": "..." }` |
| Append Markdown block | `/api/block/appendBlock` | `{ "parentID": "<doc_or_block_id>", "dataType": "markdown", "data": "..." }` |
| Update block | `/api/block/updateBlock` | `{ "id": "<block_id>", "dataType": "markdown", "data": "..." }` |
| Set document/block attributes | `/api/attr/setBlockAttrs` | `{ "id": "<id>", "attrs": { "icon": "...", "alias": "...", "bookmark": "...", "custom-key": "..." } }` |
| Get document/block attributes | `/api/attr/getBlockAttrs` | `{ "id": "<id>" }` |
| Rename document | `/api/filetree/renameDocByID` | `{ "id": "<doc_id>", "title": "..." }` |
| Remove document (guarded) | `/api/filetree/removeDocByID` | `{ "id": "<doc_id>" }` |

## API Drift and Version Verification

When an API call returns HTTP 404, a non-zero `code`, or an unexpected schema error, or when a task requires an endpoint not listed above:

1. Do not blindly guess endpoint paths or retry with invented parameter names.
2. Call `/api/system/version` first to confirm the running local SiYuan version.
3. Verify the exact endpoint path, request payload, and response schema against the official `siyuan-note/siyuan` API documentation (`API_zh_CN.md` / `API.md`) or release notes for that version before retrying.
4. If an endpoint in this skill has genuinely changed or been deprecated, complete the task using the verified endpoint and notify the user so the skill can be updated.

## Safety Guardrails

- **Read-only SQL**: Use `/api/query/sql` strictly for `SELECT` queries.
- **Pre-flight check before destructive actions**: Before calling `removeDocByID`, `removeNotebook`, `deleteBlock`, or performing bulk replacements across documents:

  1. Query the target's child block count (`SELECT COUNT(*) AS cnt FROM blocks WHERE root_id = '<id>'`) and incoming backlink count (`SELECT COUNT(*) AS cnt FROM refs WHERE def_block_id = '<id>' OR def_block_root_id = '<id>'`).
  2. Report the exact document path, block count, and backlink count to the user and wait for explicit confirmation before executing.
  3. Exception: replacing a brand-new draft just created in the current turn with zero backlinks does not require a separate pause if the user directly asked to revise it.

- **Post-write verification**: After creating or updating a document, verify with `exportMdContent` or `getBlockAttrs` to confirm clean UTF-8 rendering and saved attributes.

## Gotchas

- **SQL index lag**: Immediately after `createDocWithMd`, `/api/query/sql` can take ~1 second to reflect the new document. Use the returned `data` (document ID) directly for `setBlockAttrs` and `exportMdContent` rather than querying by `hpath` right away.
- **Environment inheritance**: Long-lived background shells may not inherit newly added Windows User environment variables; resolve `SIYUAN_TOKEN` via `[Environment]::GetEnvironmentVariable('SIYUAN_TOKEN', 'User')` when `$env:SIYUAN_TOKEN` is empty.
- **Do not expose raw IDs in chat**: Refer to notebooks and notes by their human-readable paths (for example, `Notebook / Topic / Document`) in user-facing replies.