# Specway API Library MCP server

`https://specway.com/mcp` is a remote MCP server that gives your assistant the real endpoints, parameters, schemas and authentication for 1,400+ public APIs, read from their OpenAPI docs on [Specway](https://specway.com). Code written against an API then matches the API instead of a guess.

It does two things:

- **Look up public APIs.** Search the library by name or by what an API does, then read its endpoints, parameters, schemas, authentication and guides. No account or sign-in needed.
- **Manage your own Specway docs.** After you sign in with a Specway account, list your APIs, sync one from its spec URL, turn an API on or off, hide an endpoint, or reword an endpoint's description.

This repository holds the documentation for the server. The server itself is hosted by Specway, so there is nothing to install or run.

Registry name: `com.specway/api-library`

## Set it up

The server speaks Streamable HTTP at `https://specway.com/mcp`.

### VS Code with GitHub Copilot

Add this to `.vscode/mcp.json` in your workspace, or run **MCP: Add Server** from the Command Palette and paste the URL:

```json
{
  "servers": {
    "specway": {
      "type": "http",
      "url": "https://specway.com/mcp"
    }
  }
}
```

Then open Copilot Chat in agent mode and the Specway tools are available.

### Claude

Specway is in Claude's connector directory. Open **Settings**, then **Connectors**, find **Specway** and select **Connect**.

### Claude Code

```bash
claude mcp add --transport http specway https://specway.com/mcp
```

### Claude Code plugin (server plus skills)

The plugin adds the server and four skills that teach the assistant the common jobs: calling a public API from its real docs, updating your docs from your spec, auditing your docs site, and improving endpoint descriptions.

```
/plugin install specway --marketplace specway/specway-mcp
```

The plugin connects to `https://specway.com/api/mcp`, the same server as the Claude connector, which asks you to sign in to a free Specway account when you first connect.

### Gemini CLI

```bash
gemini extensions install https://github.com/specway/specway-mcp
```

### Cursor

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "specway": { "url": "https://specway.com/mcp" }
  }
}
```

### Other clients

Any client that supports remote MCP servers over Streamable HTTP can use `https://specway.com/mcp`.

## Sign-in

Library lookups need no sign-in. The tools that manage your own docs use OAuth: the first time you call one, your client opens a Specway sign-in page.

## Use it

Ask in plain language. For example:

- "Find an API that sends SMS and show me how to authenticate."
- "How do I create a refund with the Stripe API? Write it in Python."
- "What parameters does GitHub's list repository issues endpoint take?"
- "List my Specway APIs and tell me which ones are turned off."
- "Sync my Payments API from its spec URL and tell me what changed."
- "Hide the internal health check endpoint from my docs."

## Skills

The `skills/` folder holds workflow instructions in the open Agent Skills format (one `SKILL.md` per folder). Any assistant that reads skills can use them with the server.

| Skill | What it does | Sign-in |
|-------|--------------|---------|
| `call-a-public-api` | Finds an API, reads the endpoint and its auth, then writes code that matches it | No |
| `update-docs-from-spec` | Syncs an API from its spec URL and reports breaking changes first, with a draft changelog | Yes |
| `audit-docs-site` | Reviews your docs site and returns the top fixes, changing nothing until you approve | Yes |
| `improve-endpoint-descriptions` | Rewrites thin descriptions, shows before and after, and gives you the spec change so the wording survives the next sync | Yes |

## Tools

| Tool | What it does | Sign-in |
|------|--------------|---------|
| `specway_find_api` | Finds public APIs by name or by what they do | No |
| `specway_get_site` | Reads a docs site: its APIs, base URL and auth | No |
| `specway_list_endpoints` | Lists or searches a site's endpoints | No |
| `specway_get_endpoint` | Reads one endpoint with its schemas and auth | No |
| `specway_get_guides` | Reads a site's authentication, quickstart and recipe guides | No |
| `specway_get_docs_site` | Reads your organization's docs site | Yes |
| `specway_list_apis` | Lists your APIs and whether each is on | Yes |
| `specway_get_api` | Reads one of your APIs and its endpoints | Yes |
| `specway_sync_api` | Re-reads an API's spec URL and applies the changes | Yes |
| `specway_set_api_active` | Turns one of your APIs on or off | Yes |
| `specway_set_endpoint_visible` | Hides or shows one endpoint | Yes |
| `specway_update_endpoint_description` | Rewrites one endpoint's description | Yes |

The library tools are read-only and never call the APIs they describe. The tools that change your docs are marked as such, so most clients ask before running them. Private docs never appear in the library.

A sync makes the spec the source of truth again, so a description edited through `specway_update_endpoint_description` is replaced by the spec's text on the next sync. Put lasting wording changes in the spec.

## Cost

Free. The API library costs nothing to use, and managing your own docs works on every Specway plan within its usual limits.

## More

- Full guide: [Use Specway in AI assistants](https://specway.com/help/ai-and-agents/use-specway-in-ai-assistants)
- Feature page: [specway.com/features/mcp-server](https://specway.com/features/mcp-server)
- Questions or problems: open an issue in this repository
