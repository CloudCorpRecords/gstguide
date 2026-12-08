# gstguide

GST export-refund guides, checklists and Statement 3 / Annexure B validators. gstguide is a local forwarding client for the hosted MCP service at fastgstrefund.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_refund_checklist`** — Returns the records to gather, the checks to make, the next step and the relevant guides for one stage of a service-export GST refund claim and one preparation topic. Required: `stage`, `need`.
- **`search_refund_guides`** — Finds Fast GST Refund's public guides by preparation topic and returns their slugs, titles and descriptions. Required: `query`.
- **`read_refund_guide`** — Returns one public guide as Markdown, with its source links and the date its sources were checked. Required: `slug`.
- **`explain_upload_error`** — Returns the documented checks and correction steps for one known problem with a Statement 3 or Annexure B file. Required: `document`, `issue`.
- **`check_receipt_allocation`** — Checks how bank receipts are allocated to export invoices: arithmetic, duplicate allocations, missing row references, overallocated receipts and invoice balances. Required: `invoices`, `receipts`, `allocations`.
- **`get_statement3_requirements`** — Returns the fields of the Statement 3 JSON for a GST refund of accumulated ITC on exports without payment of tax (RFD-01), the file the GST portal otherwise requires from its Excel offline utility, and where each value comes from: export invoices and notes, bank BRC/FIRC rows, and shipping detail...
- **`validate_statement3`** — Checks records for the Statement 3 JSON for a GST refund of accumulated ITC on exports without payment of tax (RFD-01), the file the GST portal otherwise requires from its Excel offline utility. Required: `data`.
- **`get_annexure_b_requirements`** — Returns the fields of the Annexure B JSON (statement of inward-supply invoices) for a GST refund of accumulated ITC (RFD-01), the file the GST portal otherwise requires from its Excel offline utility, and where each value comes from: purchase documents, tax amounts, the GSTR-2B period, reviewed I...
- **`validate_annexure_b`** — Checks records for the Annexure B JSON (statement of inward-supply invoices) for a GST refund of accumulated ITC (RFD-01), the file the GST portal otherwise requires from its Excel offline utility. Required: `data`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/gstguide mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "gstguide": {
      "command": "npx",
      "args": ["-y", "@reneturcios/gstguide", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/gstguide
docker run --rm ghcr.io/cloudcorprecords/gstguide get_refund_checklist '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
gstguide get_refund_checklist '{"stage":"preparing","need":"eligibility"}'
gstguide search_refund_guides '{"query":"test query"}'
gstguide --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `GSTGUIDE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://fastgstrefund.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so gstguide sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `gstguide error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 9 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
