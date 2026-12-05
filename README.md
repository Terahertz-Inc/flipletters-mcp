# FlipLetters MCP

[![npm](https://img.shields.io/npm/v/flipletters-mcp-server.svg)](https://www.npmjs.com/package/flipletters-mcp-server)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-green)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.flipletters%2Fmcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)


**The Model Context Protocol server for [FlipLetters](https://flipletters.com).**
FlipLetters makes split-flap and flip-dot board videos (the look of an old
train-station departure board) with synthesized mechanical sound. Boards are
written in [flipcode](https://flipletters.com/docs), a small open text format.
This MCP lets AI agents draft and validate boards, build Studio share links,
render MP4s, and send boards to a team library or a Postiz social queue.

- 📚 **Docs:** [flipletters.com/mcp](https://flipletters.com/mcp) · [flipcode reference](https://flipletters.com/docs)
- 🌐 **Endpoint:** `https://app.flipletters.com/mcp/v1` (Streamable HTTP; alias `https://app.flipletters.com/api/mcp`)
- 🔐 **Auth:** OAuth 2.1 (sign in with your FlipLetters account) or an API key from [FlipLetters Studio](https://app.flipletters.com) → **Account → API keys & agents** (keys start with `flk_`; free to create). Draft tools need neither.
- 💻 **Local, no key:** `npx -y flipletters-mcp-server` (draft tools over stdio)
- 🗂️ **Registry name:** `com.flipletters/mcp`

> This is a public listing repo (README, `server.json`, LICENSE). The hosted
> MCP runs at the endpoint above. The flipcode parser is open source (MIT) at
> [tera-sarah/flipcode](https://github.com/tera-sarah/flipcode).

---

## Connect

### Hosted

The draft tools (flipcode reference, example board, validate, template URL)
work without signing in. Render, team and Postiz tools need a FlipLetters
account: connect with **OAuth** (clients that support MCP OAuth find it from
the server's `WWW-Authenticate` header and
[`/.well-known/oauth-protected-resource`](https://app.flipletters.com/.well-known/oauth-protected-resource);
authorization server `https://app.flipletters.com`, scope `flipletters`), or
send a `flk_` key as `Authorization: Bearer flk_…`. With OAuth, leave out the
`headers` / `--header` lines below and use the client's Connect button.

**Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "flipletters": {
      "url": "https://app.flipletters.com/mcp/v1",
      "headers": { "Authorization": "Bearer YOUR_FLK_KEY" }
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http flipletters https://app.flipletters.com/mcp/v1 \
  --header "Authorization: Bearer YOUR_FLK_KEY"
```

**Claude Desktop** (`claude_desktop_config.json`, via the `mcp-remote` bridge):

```json
{
  "mcpServers": {
    "flipletters": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "https://app.flipletters.com/mcp/v1",
        "--header", "Authorization:${AUTH_HEADER}"
      ],
      "env": { "AUTH_HEADER": "Bearer YOUR_FLK_KEY" }
    }
  }
}
```

### Local stdio (draft tools work with no key)

```json
{
  "mcpServers": {
    "flipletters": {
      "command": "npx",
      "args": ["-y", "flipletters-mcp-server"],
      "env": { "FLIPLETTERS_API_KEY": "optional: flk_ key for render and team tools" }
    }
  }
}
```

Then ask: *"Make a trainboard that flips through 'NOW BOARDING', 'GATE 12', 'ON TIME'."*

---

## Tools

As of server version 0.3.1. Listing tools (`GET https://app.flipletters.com/mcp/v1`
or `tools/list`) is open, and the draft tools run without signing in. Render,
team, workspace and Postiz tools need OAuth sign-in or `Authorization: Bearer flk_…`.

### Draft (no sign-in)

| Tool | What it does |
|---|---|
| `flipletters_flipcode_reference` | The flipcode cheat sheet: directives, board types, size limits, transitions. |
| `flipletters_example_board` | A complete, valid flipcode document for a board type. |
| `flipletters_validate_board` | Parse a draft: normalized code, warnings, and a share URL. |
| `flipletters_template_url` | A readable Studio URL where each query parameter mirrors one flipcode line. |

### Render and share (sign-in)

| Tool | What it does |
|---|---|
| `flipletters_create_animation` | One call from plain text to an MP4: builds a board on a text template, checks it, and cloud-renders it under the owner's plan. Optional theme and colours. |
| `flipletters_render_board` | Start a cloud MP4 render under the key owner's plan. |
| `flipletters_render_status` | Poll a render job. |
| `flipletters_list_teams` | Teams the key owner belongs to. |
| `flipletters_share_to_team` | Share a board into a Team Library. |

### Workspaces and Postiz (sign-in)

| Tool | What it does |
|---|---|
| `flipletters_list_workspaces` | Agency projects (workspaces) for the key owner. |
| `flipletters_list_postiz_destinations` | Postiz destinations attached to a project. |
| `flipletters_list_postiz_integrations` | Connected social channels for a project's Postiz account. |
| `flipletters_share_to_postiz` | Upload media and schedule, draft, or post it through Postiz. |

Creating an account or key is free. Render usage follows the key owner's plan (free export
quota, Premium, or Studio), the same as in the Studio UI.

## Discovery

| URL | Returns |
|---|---|
| `GET https://app.flipletters.com/mcp/v1` | Server info and tool list (no key). |
| `GET https://app.flipletters.com/.well-known/mcp/server.json` | MCP server manifest. |
| `GET https://app.flipletters.com/.well-known/oauth-protected-resource` | OAuth protected-resource metadata (RFC 9728). |
| `GET https://flipletters.com/llms.txt` | Agent-readable site summary. |

## Links

- [flipletters.com](https://flipletters.com) · [Studio](https://app.flipletters.com) · [Privacy](https://flipletters.com/privacy) · [Terms](https://flipletters.com/terms)
- npm: [`flipletters-mcp-server`](https://www.npmjs.com/package/flipletters-mcp-server) · [`@flipletters/flipcode`](https://www.npmjs.com/package/@flipletters/flipcode)
- Docs: [flipletters.com/mcp](https://flipletters.com/mcp) · [Connect guide](https://flipletters.com/connect)
- Support: support@flipletters.com
