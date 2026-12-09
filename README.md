# HeavyCivilHelper connection packages

Public release source for HeavyCivilHelper's ChatGPT/Codex and Claude
connections. Both packages use the live HCH MCP service at
`https://heavycivilhelper.com/api/assistant/mcp`; each person signs in to HCH
through the provider's OAuth flow. This repository contains no account tokens,
customer project data, or development credentials.

- `plugins/chatgpt/` contains the OpenAI package, production MCP configuration,
  assistant workflow, and bundled reference forms.
- `plugins/claude/` contains the Claude plugin, production MCP configuration,
  Claude-specific workflow, proprietary license, and bundled reference forms.

The HCH Privacy Policy is at https://heavycivilhelper.com/privacy. The HCH
Terms of Service are at https://heavycivilhelper.com/terms. The Claude
plugin's `LICENSE` file defines its proprietary package terms and refers to the
Terms of Service. Each provider handles its own directory review and approval.

Runtime MCP tool schemas are served by the live HCH API, not embedded in these
packages. After an HCH server update, refresh the existing Claude connection
to reload its tool catalog. This repository intentionally contains no API
server implementation.
