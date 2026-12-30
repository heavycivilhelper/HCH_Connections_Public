# HeavyCivilHelper Claude connection

Public release package for HeavyCivilHelper's Claude plugin.

The plugin connects to HCH's production MCP service at `https://heavycivilhelper.com/api/assistant/mcp`. Each person signs in to HCH through Claude's OAuth flow. This repository contains no account tokens, customer project data, or development credentials.

- `plugins/claude/` contains the Claude plugin, production MCP configuration, Claude-specific workflow, proprietary license, and bundled reference forms.

The HCH Privacy Policy is at https://heavycivilhelper.com/privacy. The HCH Terms of Service are at https://heavycivilhelper.com/terms. The Claude plugin's `LICENSE` file defines its proprietary package terms and refers to the Terms of Service. Claude handles its own directory review and approval.

Runtime MCP tool schemas are served by the live HCH API, not embedded in this package. After an HCH server update, refresh the existing Claude connection to reload its tool catalog. This repository intentionally contains no API server implementation.

## Free plan access in the upcoming release

Sign in with a verified account and approve the connection to work with your own HCH project. Free includes one lifetime project and 200 MiB shared by uploaded files and project data. Pins, categories, lines, zones and blueprint uploads have no separate count limits. Deleting work does not restore the allowance.

Heavy AI has a separate lifetime allowance. When it runs out, Claude can still work with permitted HCH records and prepare edits that do not use Heavy AI. At 200 MiB, HCH pauses project access through Claude, including for existing connections. Review storage or change plans in HCH. You can still disconnect Claude.

The connection grants no direct HCH access to cloud drives, spreadsheets or business platforms. A standalone draft in Claude stays outside HCH until you explicitly save it through an authorized workflow.
