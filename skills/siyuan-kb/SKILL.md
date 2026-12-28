---
name: siyuan-kb
description: Use the local SiYuan Note (思源笔记) kernel API to query notebooks, documents, blocks and references, perform requested edits, verify results and maintain version-specific API compatibility.
---
# SiYuan kernel API

Keep this skill limited to the API contract, safe execution, verification and compatibility fixes. Do not store personal preferences, note content, workspace conventions or editorial rules here.

## Transport and authentication

- Use the local kernel on `127.0.0.1:6806` by default. Send UTF-8 JSON via POST with `Content-Type: application/json` and `Authorization: Token <SIYUAN_TOKEN>`. Keep credentials on the intended local endpoint.
- Read the token from the process environment. On Windows, if missing, use `[Environment]::GetEnvironmentVariable('SIYUAN_TOKEN', 'User')`. Never print, log or commit the token.
- Check HTTP status, then the JSON envelope (`code`, `msg`, `data`). Verify the expected data shape for the operation. HTTP 200 alone does not establish success.
- Use a JSON serializer. Preserve literal Markdown, newlines and Unicode across shell boundaries. For multiline input, a private temporary UTF-8 file without BOM can avoid shell quoting errors. Remove it after use.

## Endpoint reference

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

## Read and write integrity

- Use only SELECT statements with `/api/query/sql`. Resolve targets by notebook and path, then use their IDs. For example, `SELECT id, box, hpath FROM blocks WHERE type='d'`. Validate IDs and escape SQL string literals.
- For substantial edits, back up original block Markdown, IDs, attributes and exports privately outside Git. Re-read targets before writing to detect concurrent changes. Preserve unrelated attributes and referenced IDs. Replacing a container can remove its descendants.
- Before destructive operations or bulk replacement, check the affected documents, descendants and incoming references. For a document, count blocks with `SELECT COUNT(*) FROM blocks WHERE root_id='<doc_id>'` (includes the root) and references with `SELECT COUNT(*) FROM refs WHERE def_block_root_id='<doc_id>'`. For a block, inspect its subtree and check `def_block_id` for each affected ID. Confirm scope and impact before proceeding.
- Read back affected blocks, attributes, sibling order and reference targets. Document exports may include linked content as footnotes. Verify the target's own blocks by root ID.
- SQL indexing can lag writes. After creation, use the document ID returned in `data`. Retry reads with a bounded delay. After a timeout or ambiguous response, check the actual state before repeating a write.

## Compatibility and agent maintenance

1. When an endpoint is missing, behaves unexpectedly or requires an undocumented payload, read `/api/system/version`. Distinguish authentication, invalid input, stale indexes and transport failures from contract changes.
2. Check the official [SiYuan repository](https://github.com/siyuan-note/siyuan) at the matching release tag. Verify route, request fields and response shape against API documentation, kernel handlers or contract tests. Do not guess endpoint names or probe by replaying writes.
3. Validate with read-only calls where possible. Verify write behavior only within the authorized task or an isolated test fixture. If evidence is inconclusive, leave the contract unchanged and report the uncertainty.
4. When a correction is verified, the agent updates this skill directly. Record the applicable version and reproducible technical behavior using generic placeholders. Check the diff for sensitive data, validate the change and synchronize maintained copies under the applicable repository permissions.

## Observed behavior

- SiYuan 3.9.1: `updateBlock` on a code block accepted multiple top-level Markdown blocks but retained only the first. Use one replacement block per update. Insert additional siblings with `insertBlock` or `appendBlock`, then verify their order and content.
