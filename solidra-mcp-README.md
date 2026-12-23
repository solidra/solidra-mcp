# Solidra MCP Server

**Design by words.** Solidra is a solo-built desktop 3D CAD with a built-in [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server, so AI assistants can operate a real parametric CAD in natural language.

Most text-to-CAD tools generate a mesh. Solidra is a parametric CAD (Open CASCADE kernel): your AI edits dimensions and features, and dimensioned drawings update with them.

- Website: https://solidra.duckdns.org/en/
- 42-second demo: https://www.youtube.com/watch?v=C-dvUAh8ggk

> This repository documents the MCP server built into the Solidra desktop app. The app itself is a separate download from the website above; there is no standalone server package to install from this repo.

## What the AI can do

Describe a part in words and get a parametric model plus dimensioned drawings. Solidra includes:

- Parts and assemblies, with dimensioned three-view drawings
- Gears and cams with dimension & strength calculations
- Sheet metal with flat patterns
- Weldments with JIS steel sections and cut lists
- Feature reconstruction from imported STEP files (holes, extrusions, fillets)
- Mesh to Solid conversion
- Stress analysis with pass/fail display against a target safety factor
- Assembly instruction manuals as PDF, generated from the exploded view

## Connect your AI assistant

1. Download and install Solidra from https://solidra.duckdns.org/en/ (Windows / Mac (Apple Silicon) / Linux).
2. In Solidra, enable the MCP server in the Tools tab.
3. Connect your MCP client to the local endpoint:

   ```
   http://127.0.0.1:47820/mcp
   ```

   Claude Code:

   ```sh
   claude mcp add --transport http solidra http://127.0.0.1:47820/mcp
   ```

   Claude Desktop can connect via `mcp-remote` (Node.js required).

AI operation via MCP is included in the free edition.

## Pricing and data

- Free for students and non-commercial use, including AI/MCP operation
- Standard and Pro plans available for commercial use and advanced features
- Local-only: your CAD data stays on your PC, no login required
- UI languages: Japanese, English (beta), Simplified Chinese (beta), Traditional Chinese (beta)

## About

Solidra is built solo by Yusuke Sakai in Japan and ships almost daily. Feedback on the English UI (beta) is especially welcome.
