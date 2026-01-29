# Feishu Docx Exporter

Export Feishu/Lark cloud documents to Markdown format for AI analysis and integration.

## Setup

### Installation

```bash
pip install feishu-docx
```

### Authentication

Use User Access Token for authentication:

```bash
feishu-docx export "<FEISHU_URL>" -t "<USER_ACCESS_TOKEN>"
```

### Required Permissions

To fully export Feishu documents (including embedded sheets, images, @mentions, etc.), the following permissions must be authorized:

| Permission Scope | Description |
|------------------|-------------|
| `docx:document:readonly` | View cloud documents |
| `wiki:wiki:readonly` | View knowledge base |
| `drive:drive:readonly` | View cloud space files (image download) |
| `sheets:spreadsheet:readonly` | View spreadsheets (embedded sheets) |
| `bitable:app:readonly` | View multidimensional tables |
| `board:whiteboard:node:read` | View whiteboards |
| `contact:contact.base:readonly` | Get user basic info (@username display) |
| `offline_access` | Offline access (get refresh_token) |

### One-Click Authorization

If you encounter permission errors, authorize all required permissions at once using this URL format:

```
https://open.feishu.cn/app/<APP_ID>/auth?q=docx:document:readonly,docx:document,wiki:wiki:readonly,wiki:wiki,wiki:node:read,drive:drive:readonly,sheets:spreadsheet:readonly,bitable:app:readonly,board:whiteboard:node:read,contact:contact.base:readonly,offline_access&op_from=openapi&token_type=user
```

Replace `<APP_ID>` with your Feishu app ID (e.g., `cli_a9f1ab6dde399bc2`).

After authorization, obtain a new User Access Token and use it with the `-t` flag.

### Configuration (Alternative)

If using app credentials instead of User Access Token:

```bash
feishu-docx config set --app-id YOUR_APP_ID --app-secret YOUR_APP_SECRET
feishu-docx auth
```

For Lark (overseas version), add the `--lark` flag to commands.

## Commands

### Export Documents

Export any Feishu document URL to Markdown:

```bash
# Basic export to directory
feishu-docx export "<FEISHU_URL>" -o ./output

# Output to console (useful for piping to AI)
feishu-docx export "<URL>" --stdout
feishu-docx export "<URL>" -c

# Export with block IDs (for later updates)
feishu-docx export "<URL>" --with-block-ids
feishu-docx export "<URL>" -b

# Custom filename
feishu-docx export "<URL>" -o ./docs -n meeting_notes

# Spreadsheet table format
feishu-docx export "<URL>" --table md
```

### Supported Document Types

| Type | Description |
|------|-------------|
| docx | Cloud documents → Markdown with images |
| sheet | Spreadsheets → Markdown tables |
| bitable | Multidimensional tables → Markdown tables |
| wiki | Knowledge base nodes → Auto-resolved exports |

### Create Documents

Create a new Feishu document:

```bash
# Create with inline content
feishu-docx create "Document Title" -c "# Heading\n\nContent here"

# Create from file
feishu-docx create "Document Title" -f ./content.md
```

### Write to Documents

Append content to existing documents:

```bash
feishu-docx write "<FEISHU_URL>" -c "## New Section\n\nAppended content"
feishu-docx write "<FEISHU_URL>" -f ./additional_content.md
```

### Update Specific Blocks

Update specific blocks using block IDs (export with `-b` first to get block IDs):

```bash
feishu-docx update "<FEISHU_URL>" -b block_id -c "Updated content"
```

### Export Wiki Space

Batch export entire wiki space with hierarchy:

```bash
feishu-docx export-wiki-space "<WIKI_SPACE_URL>" -o ./wiki_output
```

### Export Workspace Schema

Export APaaS database structure:

```bash
feishu-docx export-workspace-schema "<WORKSPACE_URL>" -o ./schema_output
```

## Python API

```python
from feishu_docx import FeishuExporter

# Initialize exporter
exporter = FeishuExporter(app_id="YOUR_APP_ID", app_secret="YOUR_APP_SECRET")

# Export document content
content = exporter.export_content("https://xxx.feishu.cn/wiki/xxx")
print(content)
```

## AI Agent Workflow

For AI agents working with Feishu documents:

1. **Read**: Export documents with `--stdout` to get content directly
2. **Analyze**: Process the Markdown content
3. **Update**: Use `--with-block-ids` to export, then `update` command to modify specific blocks

Example workflow:

```bash
# Step 1: Export with block IDs for reference
feishu-docx export "<URL>" -b -c > document.md

# Step 2: After AI analysis, update specific block
feishu-docx update "<URL>" -b "<BLOCK_ID>" -c "AI-generated content"
```

## Features

- Automatic image downloading to document-named folders
- Token caching with automatic refresh
- Block ID tracking via HTML comments for targeted updates
- Support for both Feishu (China) and Lark (overseas)
- TUI mode available: `feishu-docx tui`
