# @pipeworx/un-treaties

Participation status of multilateral treaties deposited with the UN Secretary-General: who signed, who ratified or acceded and when, and the declarations, reservations and objections on file.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 6327+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `un_treaties_search(query?, chapter?, limit?)` — find a treaty id by title words and/or subject chapter (1-29, e.g. 4 Human Rights, 27 Environment). Returns id, title, place and date concluded.
- `un_treaty_status(treaty_id, participant?, include_declarations?, limit?)` — one treaty: entry into force, registration, signatory and party counts, every participant's signature and ratification/accession/succession date. With `participant`, that state's dates plus its declarations, reservations and objections in full text.
- `un_treaties_state_check(participant, treaty_ids)` — one state across up to 5 treaties: signed, ratified, and whether reservations or objections exist.

## Auth

Keyless.

## Data sources

- United Nations Office of Legal Affairs, Treaty Section — United Nations Treaty Collection, "Multilateral Treaties Deposited with the Secretary-General" (https://treaties.un.org). Read live on every call; nothing is stored.

## What is and is not covered

Only treaties whose depositary is the UN Secretary-General (the 29 status chapters). Bilateral treaties, the UN Treaty Series text archive, treaty full text, and treaties deposited elsewhere (for example the Council of Europe) are not searchable here. State names follow UN spelling ("Viet Nam", "United States of America"). A date in square brackets is flagged `bracketed` and carries the UN's raw text unchanged. A record for a terminated treaty can have no participant table. There is no single "all treaties for a state" list upstream, so the state tool takes the treaty ids you supply.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "un-treaties": {
      "url": "https://gateway.pipeworx.io/un-treaties/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/un-treaties/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/un-treaties/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/un-treaties/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 6327+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/un_treaties_search \
  -H 'Content-Type: application/json' \
  -d '{"query":"torture","chapter":"4"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/un_treaties_search`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-un-treaties` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/un-treaties/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "un-treaties": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-un-treaties"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Un Treaties data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
