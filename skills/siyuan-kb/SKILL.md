---
name: siyuan-kb
description: Read, write, search, organize, and maintain a local SiYuan Note (思源笔记) knowledge base via the local kernel API. Use whenever the user mentions 思源, 思源笔记, SiYuan, 知识库, saving notes or troubleshooting steps into their knowledge base, searching or querying existing notes, updating documents, or organizing topics, tags, Callouts, Mermaid diagrams, block references, and SQL embed blocks.
---
# siyuan-kb

Manage a local SiYuan Note (思源笔记) knowledge base with clean, high-readability SiYuan formatting (SFMD), structured document attributes, API version self-verification, and pre-flight safety checks before destructive operations.

## When to Use

- Save conversation conclusions, technical configs, or troubleshooting logs into SiYuan Note.
- Search, read, or synthesize existing notes via full-text or SQL queries.
- Update, append to, rename, or reorganize existing documents and topics.
- Enhance notes with SiYuan-native features (icons, aliases, bookmarks, tags, Callouts, Mermaid diagrams, collapsible headings, block references, and SQL embed blocks).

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

- Start with the user's existing hierarchy. Group technical notes by platform, service and subtopic where useful. Let personal topics follow how the owner looks things up.
- Keep child document titles ultra-short and path-scoped; avoid repeating parent context or filler words when the path already provides it.
- Treat parent/topic documents as human-facing **hub pages** (real system/topic overview, user's quick entry points, clickable `((child-doc-id "Title"))` navigation cards, and optional topology diagram) rather than empty folders. Never put AI agent internal rules onto user-facing pages.
- Whenever adding a new child document, keep the parent hub page's navigation list in sync.
- Keep top-level topics independent. Limit navigation and block references to the same top-level tree unless the owner explicitly requests a cross-topic link. Check both directions, including tables and footers.
- Preserve document and block IDs, custom icons, user attributes and folds. Edit the smallest affected block in place. Never clear children to refresh a page. When renaming, keep useful old search terms as aliases and review static reference labels.
- Before creating a new topic or document, query existing notebooks and document paths (`lsNotebooks` + `SELECT box, hpath, content FROM blocks WHERE type='d'`) so new notes land in the right place without duplicates.

## Readability and SiYuan-Native Formatting (SFMD)

Prioritize human scannability and clean editorial rhythm over decorative box clutter:

- **Personal retrieval**: Lead with the owner's most likely question. Link short symptom labels directly to the relevant heading. Give a diagnostic step, what the result means and a next action. Use tables for comparisons and short decision branches. Skip empty templates and unverified device details.
- **Personal technical notes**: Assume the owner knows the common controls. Keep details worth remembering, symptoms, how to interpret output and next steps. Omit acceptance dates, release history, project status and routine version stamps. Keep versions only when they change compatibility or troubleshooting. Verify behavior against matching source or documentation, and distinguish local observations from examples. Never infer an exposed service from a firewall exception.
- **Safe copying**: Keep read-only checks, state changes and different execution hosts in separate code blocks. Put the impact and prerequisites before the action. Prefer preview commands when supported. Never execute note examples as part of editing.

- **Single-column reading flow for content pages**: Keep regular knowledge and troubleshooting pages single-column with generous breathing room. Reserve horizontal Super Blocks (`{{{col ...}}}`) strictly for top-level hub/portal pages (compact summary cards and navigation grids), never for stuffing body paragraphs into narrow side-by-side colored boxes.
- **Outline-first headings**: Put every distinct topic or mechanism under a standard `##` / `###` heading so SiYuan's Outline panel works cleanly for jumping (do not hide major topics inside Callout titles).
- **Focus on non-obvious details**: For tools the user already knows, skip obvious beginner steps and spend space on uncommon options, subtle mechanisms, edge-case behaviors, and copy-paste commands.
- **Restrained Callouts**: Reserve warnings for consequential actions. Hub cards can use native Callouts with short labels and one or two links. Check line wrapping at the actual reading width. Prefer native blocks that work without extra themes or plugins.
- **Fold long reference blocks**: For long rule lists or secondary command blocks, place them under a `###` heading and set `fold: "1"` via `setBlockAttrs` so the page stays crisp by default and expands on click.
- **Document Attributes (`setBlockAttrs`)**: Set `icon` (Unicode emoji hex only when no custom icon exists), `alias` (comma-separated search aliases), `bookmark`, and `custom-*` metadata.
- **Tags, Diagrams, and Links**: Wrap tags with `#` on both sides (`#Topic# #Guide#`), use fenced `mermaid` blocks for topologies/flows (quoting labels with parentheses, brackets, or colons), and connect related notes with `((block-id "anchor text"))`.

## Core Kernel API Endpoints

All endpoints accept `POST` with JSON body and header `Authorization: Token <SIYUAN_TOKEN>`:

| Purpose | Endpoint | Key Payload Fields |
| :--- | :--- | :--- |
| Check kernel version | `/api/system/version` | `{}` |
| List notebooks | `/api/notebook/lsNotebooks` | `{}` |
| Query blocks (read-only) | `/api/query/sql` | `{ "stmt": "SELECT ..." }` |
| Export document Markdown | `/api/export/exportMdContent` | `{ "id": "<doc_id>" }` |
| Get child blocks | `/api/block/getChildBlocks` | `{ "id": "<doc_or_block_id>" }` |
| Create document from Markdown | `/api/filetree/createDocWithMd` | `{ "notebook": "<box_id>", "path": "/Topic/Title", "markdown": "..." }` |
| Append Markdown block | `/api/block/appendBlock` | `{ "parentID": "<doc_or_block_id>", "dataType": "markdown", "data": "..." }` |
| Insert before a sibling | `/api/block/insertBlock` | `{ "nextID": "<sibling_id>", "dataType": "markdown", "data": "..." }` |
| Update block | `/api/block/updateBlock` | `{ "id": "<block_id>", "dataType": "markdown", "data": "..." }` |
| Delete block | `/api/block/deleteBlock` | `{ "id": "<block_id>" }` |
| Set document/block attributes | `/api/attr/setBlockAttrs` | `{ "id": "<id>", "attrs": { "icon": "...", "alias": "...", "bookmark": "...", "fold": "1" } }` |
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
- **Pre-flight check before destructive actions**: Before calling `removeDocByID`, `removeNotebook`, `deleteBlock` (outside an explicitly requested in-place rewrite), or performing bulk replacements across documents:

  1. Query the target's child block count (`SELECT COUNT(*) AS cnt FROM blocks WHERE root_id = '<id>'`) and incoming backlink count (`SELECT COUNT(*) AS cnt FROM refs WHERE def_block_id = '<id>' OR def_block_root_id = '<id>'`).
  2. Report the exact document path, block count, and backlink count to the user and wait for explicit confirmation before executing.

- **Before editing**: For substantial revisions save private local copies of original block Markdown, IDs, attributes and document exports outside Git. Recheck target text before writing. Stop on conflicting edits. Do not send note content to search engines or publish it with skill changes.
- **Post-write verification**: Check the target's own blocks by root ID, original IDs, link targets, code, folds, custom icons and UTF-8. Exports may expand linked documents into footnotes, so a match in an export alone can be misleading. For layout changes inspect visible cards, diagrams and links in the local client when available.

## Gotchas

- **One block per update**: On SiYuan 3.9.1, updating a code block with multiple top-level Markdown blocks returned success but retained only the first. Use `updateBlock` for one block and `insertBlock` or `appendBlock` for additional siblings. Verify order and content after indexing. Check the existing siblings before retrying an insertion.
- **Folding scope**: A folded heading can hide subsequent navigation. End a folded section with a peer or higher-level heading before links that must stay visible.

- **SQL index lag**: Immediately after `createDocWithMd`, `/api/query/sql` can take ~1 second to reflect the new document. Use the returned `data` (document ID) directly for `setBlockAttrs` and `exportMdContent` rather than querying by `hpath` right away.
- **Environment inheritance**: Long-lived background shells may not inherit newly added Windows User environment variables; resolve `SIYUAN_TOKEN` via `[Environment]::GetEnvironmentVariable('SIYUAN_TOKEN', 'User')` when `$env:SIYUAN_TOKEN` is empty.
- **Do not expose raw IDs in chat**: Refer to notebooks and notes by their human-readable paths (for example, `Notebook / Topic / Document`) in user-facing replies.
