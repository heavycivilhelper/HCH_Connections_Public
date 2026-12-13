# HeavyCivilHelper Claude connection

Public release package for HeavyCivilHelper's Claude plugin.

The plugin connects to HCH's production MCP service at `https://heavycivilhelper.com/api/assistant/mcp`. Each person signs in to HCH through Claude's OAuth flow. This repository contains no account tokens, customer project data, or development credentials.

- `plugins/claude/` contains the Claude plugin, production MCP configuration, Claude-specific workflow, proprietary license, and bundled reference forms.

The HCH Privacy Policy is at https://heavycivilhelper.com/privacy. The HCH Terms of Service are at https://heavycivilhelper.com/terms. The Claude plugin's `LICENSE` file defines its proprietary package terms and refers to the Terms of Service. Claude handles its own directory review and approval.

Runtime MCP tool schemas are served by the live HCH API, not embedded in this package. After an HCH server update, refresh the existing Claude connection to reload its tool catalog. This repository intentionally contains no API server implementation.
