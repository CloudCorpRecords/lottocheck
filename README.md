# lottocheck

Lottery toolkit: seeded picks, official draw results, and ticket checks against published draws. lottocheck is a local forwarding client for the hosted MCP service at tools.intoperson.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`pick_numbers`** — Random numbers for a lottery game, 1 to 10 sets.
- **`get_draw`** — The winning numbers of the latest draw, or of one past draw. Required: `game`.
- **`check_ticket`** — Compare your numbers with a draw (the latest unless you give one). Required: `game`, `numbers`.
- **`sentence_numbers_link`** — For a user who wants lottery numbers drawn from a sentence of their own (a wish, a name, a question). Required: `text`.
- **`prismtect_number`** — A personal two-digit number from the Prismtect glass prism, for a user who asks for a lucky number, a number of their own or a number for today.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/lottocheck mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "lottocheck": {
      "command": "npx",
      "args": ["-y", "@reneturcios/lottocheck", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/lottocheck
docker run --rm ghcr.io/cloudcorprecords/lottocheck pick_numbers '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
lottocheck pick_numbers '{}'
lottocheck get_draw '{"game":"kr645"}'
lottocheck --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://tools.intoperson.com/mcp/lottery`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so lottocheck sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `lottocheck error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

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
