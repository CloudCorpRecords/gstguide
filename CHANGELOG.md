# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.fastgstrefund/fast-gst-refund MCP server (v1.3.1). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_refund_checklist`, `search_refund_guides`, `read_refund_guide`, `explain_upload_error`, `check_receipt_allocation`, `get_statement3_requirements`, `validate_statement3`, `get_annexure_b_requirements`, `validate_annexure_b` — the full captured surface, 9 of 9 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `gstguide error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
