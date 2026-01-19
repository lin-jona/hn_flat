# HN Flat

A tool to fetch and flatten Hacker News discussions into clean, readable markdown format. This project provides both a standalone CLI script and an MCP (Model Context Protocol) server for AI assistants.

## Features

- 📖 **Flatten nested HN discussions** into readable markdown with proper threading
- 🎯 **Smart comment condensation** to focus on high-quality content
- 🤖 **MCP server integration** for seamless use with AI assistants (Claude Desktop, etc.)
- 📊 **YAML frontmatter** with post metadata
- 🔗 **Author attribution** and reply counts for each comment
- 🚀 **Zero-config execution** with `uv run`

## Installation

This project uses [uv](https://github.com/astral-sh/uv) for dependency management and execution. No manual installation required!

```bash
# Install uv if you haven't already
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Usage

### Standalone CLI

```bash
# Basic usage - fetch and display HN discussion
uv run hn_flat.py https://news.ycombinator.com/item?id=12345

# Condense comments to 50% (removes low-weight comments)
uv run hn_flat.py https://news.ycombinator.com/item?id=12345 --condense 0.5

# Save to file
uv run hn_flat.py https://news.ycombinator.com/item?id=12345 -o discussion.md

# Disable frontmatter
uv run hn_flat.py https://news.ycombinator.com/item?id=12345 --no-frontmatter
```

### MCP Server

The MCP server exposes HN discussion fetching as a tool for AI assistants:

```bash
# Run the MCP server
uv run hn_flat_mcp.py
```

Add to your Claude Desktop config (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "hn-flat": {
      "command": "uv",
      "args": ["run", "/path/to/hn_flat_mcp.py"]
    }
  }
}
```

## Architecture

The tool is structured in modular components:

1. **HTML Fetching** - Retrieves HN pages with proper headers
2. **Comment Parsing** - Extracts comment data from HTML using BeautifulSoup
3. **Tree Building** - Reconstructs the nested comment structure
4. **Condensation** (optional) - Removes low-weight comments based on reply count
5. **Markdown Rendering** - Generates clean, readable markdown output

## Requirements

- Python >= 3.10
- Dependencies (auto-managed by uv):
  - `beautifulsoup4` - HTML parsing
  - `requests` - HTTP client
  - `fastmcp` - MCP server (for `hn_flat_mcp.py` only)

## Fork Attribution

This project is forked from [reorx/scripts](https://github.com/reorx/scripts/tree/master) with enhancements for MCP integration and improved documentation.

## License

MIT