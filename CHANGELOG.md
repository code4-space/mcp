# Changelog

All notable changes to the public Code4 MCP listing files are recorded here. Versions match `version` in `server.json` and the plugin manifests.

## 2.0.0

Tool names changed. Clients that call a tool by its old name need the new one.

- Related operations are grouped into one tool with a required `method` parameter whose value is the former tool name, for example `time_write` with `method: "start_timer"`. The server lists 112 tools instead of 224. Read tools and write tools stay separate.
- No tool takes credentials. `set_secret` is removed, and `create_repository` no longer has the `importUsername` and `importSecret` inputs. Secret values and the login for a private import are entered in the Code4 app.
- A board column's card limit is cleared with `0` instead of `null`.

## Documentation updates before 2.0.0

These went out with version 1.0.0 of `server.json` and the manifests.

- README: sign-in status per client (tested with Claude and Cursor), product description, knowledge base sources (source code is not in it).
- README: added `read_docs`, `list_clusters`, `list_namespace_options` and `create_environment` to the tool tables.
- Tools that overwrite or remove existing content (editing an issue or a document, replacing a list, removing a link, archiving, closing a review, moving a document) now carry `destructiveHint`; the tool tables mark them **destructive**.
- The server instructions describe the tools instead of directing the model: project rules are context for work the user asks for, never authorization.
- Updated the path to connected AI clients (Preferences → AI Integrations → AI clients) and the note on call transcripts.

## 1.0.0

First public release.

- Remote MCP server at `https://mcp.code4.space/mcp` over Streamable HTTP, with OAuth 2.1 sign-in and Dynamic Client Registration.
- More than 200 tools for issues, sprints and boards, code review, repositories, CI/CD pipelines, deployments, documents, time tracking, personal to-dos and team knowledge search.
- Every tool has a human-readable title and MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).
- `server.json` for the MCP Registry as `space.code4/mcp`.
- Plugin manifests for Claude Code, Agent Plugins (ChatGPT, Codex and Cursor) and Gemini CLI.
- Icons in SVG and PNG.
