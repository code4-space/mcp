<p align="center">
  <img src="icons/png/code4-icon-256.png" width="96" height="96" alt="Code4">
</p>

<h1 align="center">Code4 MCP server</h1>

<p align="center">
  Connect Claude, Cursor, VS Code and other MCP clients with OAuth sign-in to your Code4 workspace.
</p>

[Code4](https://code4.space) is a software development platform for teams and AI agents: issues and boards, git hosting and code review, CI/CD pipelines, deployments to your own Kubernetes, documents, chat and calls. Chat messages, issues, code reviews, documents, call transcripts and commit messages go into one knowledge base that answers under each person's own permissions. The source code of your repositories is part of it too: assistants search it with full-text code search and symbol lookup, without embeddings.

The Code4 MCP server is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server. With it, your AI assistant works with your issues, code reviews, repositories, pipelines, deployments and documents, and searches what your team discussed and decided, as you and with your permissions.

This repository holds the public listing files for MCP directories and clients: `server.json`, plugin manifests, icons and this guide. The server itself is hosted by Code4; there is nothing to install or run locally.

| | |
|---|---|
| Server URL | `https://mcp.code4.space/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with your Code4 account |
| Recommended server name | `c4` |
| Registry name | `space.code4/mcp` |
| Tools | 112, grouped by operation |

## Contents

- [Before you start](#before-you-start)
- [Connect your client](#connect-your-client)
- [How sign-in works](#how-sign-in-works)
- [Tools](#tools)
- [Permissions and security](#permissions-and-security)
- [Data handling](#data-handling)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [Files in this repository](#files-in-this-repository)

## Before you start

- You need a Code4 account and membership in at least one organization. [Sign up](https://code4.space/signup) if you do not have one.
- Your AI client must support remote MCP servers over Streamable HTTP **with OAuth sign-in**. Code4 does not accept a static token in a header, so clients that only support API keys cannot connect.
- If you add the server by hand, name it `c4`. The ready-made commands and prompts that Code4 gives you for coding agents call the tools as `mcp__c4__*`. When you install Code4 from a client's directory or as a plugin, the client picks the name, and that is fine.

Ready-made commands are also in the Code4 app under **Preferences → AI Integrations → AI clients**.

**Current status:** sign-in is tested end to end with Claude (claude.ai, Claude Desktop and Claude Code), Cursor and VS Code (GitHub Copilot). The other clients below use the same OAuth sign-in, but we have not tested each of them end to end yet; their sections say so.

We test new client versions as they come out. If a client below does not connect, write to support@code4.space with the client name and version.

## Connect your client

On first use, your client opens a browser window with the Code4 sign-in page. Sign in, then approve access on the consent screen. The name shown on the consent screen is the name the client gave itself.

### Claude Code

```sh
claude mcp add --scope user --transport http c4 https://mcp.code4.space/mcp
```

Then run `/mcp` in Claude Code, select `c4` and choose **Authenticate**. `--scope user` makes the server available in every project, not only in the current folder.

You can also install it as a Claude Code plugin from this repository:

```text
/plugin marketplace add code4-space/mcp
/plugin install code4@code4
```

### Claude (web, desktop and mobile)

1. Open **Customize → Connectors**, click **+ Add**, then **Add custom connector**.
2. Name: `Code4`. Remote MCP server URL: `https://mcp.code4.space/mcp`.
3. Under **Advanced settings → OAuth client**, choose **Register automatically**.
4. Click **Connect** and sign in to Code4.

On Team and Enterprise plans, an Owner first adds the connector in **Organization settings → Connectors**. Turn the connector on for a conversation from the **+** menu → **Connectors**. Connectors you add in Claude on the web also work in Claude Desktop and the mobile apps.

### ChatGPT

Sign-in from ChatGPT is not tested end to end yet. If it does not connect, write to support@code4.space.

1. Open **Settings → Apps → Advanced settings** and turn on **Developer mode**.
2. In **Settings → Apps**, click **Create app**.
3. Name: `Code4`. MCP server URL: `https://mcp.code4.space/mcp`. Authentication: **OAuth**.
4. Sign in to Code4 when asked.

To use it, choose **Developer mode** from the **+** menu in a conversation and select Code4. Developer mode availability depends on your ChatGPT plan.

### Codex CLI

Sign-in from Codex is not tested end to end yet. If it does not connect, write to support@code4.space.

```sh
codex mcp add c4 --url https://mcp.code4.space/mcp
codex mcp login c4
```

If sign-in fails at the client registration step, run `codex mcp login c4 --oauth-client-registration dcr`.

### Cursor

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=c4&config=eyJ1cmwiOiJodHRwczovL21jcC5jb2RlNC5zcGFjZS9tY3AifQ%3D%3D)

The button opens Cursor with this deeplink. You can also paste it into your browser:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=c4&config=eyJ1cmwiOiJodHRwczovL21jcC5jb2RlNC5zcGFjZS9tY3AifQ%3D%3D
```

Or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "c4": { "url": "https://mcp.code4.space/mcp" }
  }
}
```

Open **Cursor Settings → MCP** and click **Connect** next to `c4` if Cursor asks you to sign in.

### VS Code (GitHub Copilot)

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Code4-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=c4&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.code4.space%2Fmcp%22%7D)

The button opens VS Code with this install link:

```text
vscode:mcp/install?%7B%22name%22%3A%22c4%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.code4.space%2Fmcp%22%7D
```

For VS Code Insiders, replace `vscode:` with `vscode-insiders:`.

Or from the command line:

```sh
code --add-mcp '{"name":"c4","type":"http","url":"https://mcp.code4.space/mcp"}'
```

Or in `.vscode/mcp.json`:

```json
{
  "servers": {
    "c4": { "type": "http", "url": "https://mcp.code4.space/mcp" }
  }
}
```

VS Code sends at most 128 tools per request. Code4 lists 112, so they fit; if you use other servers too, open **Configure Tools** in the chat view and keep the tools you need.

### Gemini CLI

Sign-in from Gemini CLI is not tested end to end yet. If it does not connect, write to support@code4.space.

Install the extension from this repository:

```sh
gemini extensions install https://github.com/code4-space/mcp
```

Or add the server directly:

```sh
gemini mcp add --transport http c4 https://mcp.code4.space/mcp
```

Or in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "c4": { "httpUrl": "https://mcp.code4.space/mcp" }
  }
}
```

Gemini CLI opens the sign-in page the first time it calls a Code4 tool. You can also start sign-in with `/mcp auth c4` in a Gemini CLI session.

### Devin Desktop (formerly Windsurf)

Sign-in from Devin Desktop and Windsurf is not tested end to end yet. If it does not connect, write to support@code4.space.

Add this to `~/.config/devin/mcp_config.json` (on Windows, `%APPDATA%\devin\mcp_config.json`):

```json
{
  "mcpServers": {
    "c4": { "url": "https://mcp.code4.space/mcp" }
  }
}
```

Versions released as Windsurf read `~/.codeium/windsurf/mcp_config.json` and use `serverUrl` instead of `url`:

```json
{
  "mcpServers": {
    "c4": { "serverUrl": "https://mcp.code4.space/mcp" }
  }
}
```

When the server shows **Needs auth**, click **Authenticate**.

### Zed

Sign-in from Zed is not tested end to end yet. If it does not connect, write to support@code4.space.

Add this to your Zed `settings.json`:

```json
{
  "context_servers": {
    "c4": { "url": "https://mcp.code4.space/mcp" }
  }
}
```

Zed starts the sign-in flow on its own.

### Cline

Sign-in from Cline is not tested end to end yet. If it does not connect, write to support@code4.space.

In **MCP Servers → Configure**, add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "c4": { "type": "streamableHttp", "url": "https://mcp.code4.space/mcp" }
  }
}
```

The type must be exactly `streamableHttp`. See also [llms-install.md](llms-install.md).

### Other clients

Any client that supports remote MCP servers with OAuth can connect. Most accept this configuration:

```json
{
  "mcpServers": {
    "c4": { "type": "http", "url": "https://mcp.code4.space/mcp" }
  }
}
```

## How sign-in works

- The server answers an unauthenticated request with `401` and a `WWW-Authenticate` header that points to its OAuth protected resource metadata: `https://mcp.code4.space/.well-known/oauth-protected-resource/mcp`.
- The metadata names the Code4 authorization server.
- Your client registers itself there automatically (Dynamic Client Registration), then signs you in with the authorization code flow and PKCE (S256). Requested scopes: `openid profile email offline_access`.
- You sign in with your Code4 account and approve access on the consent screen. Your client stores the tokens; the configuration never contains a key or a password.
- Personal access tokens work with the Code4 API, not with the MCP server.

## Tools

The server lists 112 tools. Related operations are grouped into one tool with a required `method` parameter: for example, `time_write` with `method: "start_timer"` starts a timer, and `review_read` with `method: "get_code_review"` reads a merge request. A group never mixes reads with writes. Each tool has a human-readable title and MCP annotations: read-only tools carry `readOnlyHint`, and tools that may overwrite, remove or irreversibly change data carry `destructiveHint`.

In the table, **read** marks a read-only tool and **write** a tool that changes data; **destructive** means it carries `destructiveHint`. The last column lists the values of `method` for a grouped tool.

<details>
<summary><b>All tools</b> (112)</summary>

| Tool | Title | Kind | Operations (`method`) |
|---|---|---|---|
| `whoami` | Get my profile | read |  |
| `people_read` | Find and resolve people | read | `find_people`, `resolve_people` |
| `get_project_rules` | Get project rules for agents | read |  |
| `list_skills` | List team skills | read |  |
| `get_skill` | Get team skill | read |  |
| `read_skill_file` | Read team skill file | read |  |
| `get_organization_rules` | Get organization rules for agents | read |  |
| `skill_write` | Create or update a skill | write, destructive | `create_skill`, `update_skill` |
| `delete_skill` | Delete team skill | write, destructive |  |
| `rules_write` | Edit agent rules | write, destructive | `set_organization_rules`, `set_project_rules` |
| `get_platform_guide` | Get platform guide | read |  |
| `read_docs` | Read product documentation | read |  |
| `list_projects` | List projects | read |  |
| `create_project` | Create project | write |  |
| `project_read` | Read a project | read | `get_project`, `list_project_members` |
| `update_project` | Update project and members | write, destructive |  |
| `list_repositories` | List repositories | read |  |
| `create_repository` | Create repository | write |  |
| `list_issues` | List issues | read |  |
| `get_issue` | Get issue | read |  |
| `list_issue_statuses` | List issue statuses | read |  |
| `create_issue` | Create issue | write |  |
| `subtasks_write` | Create subtasks | write | `create_subtask`, `create_subtasks` |
| `issue_links_write` | Edit issue links and watchers | write, destructive | `set_issue_parents`, `link_issue_code`, `unlink_issue_code`, `add_issue_watcher`, `remove_issue_watcher` |
| `issue_read` | Read issue details | read | `list_checklist`, `get_issue_comment`, `list_issue_boards`, `list_issue_code_links`, `list_issue_watchers`, `list_description_versions`, `get_description_version`, `list_deleted_issues`, `list_project_tags` |
| `checklist_write` | Add or tick checklist items | write | `add_checklist`, `complete_checklist_items` |
| `checklist_edit` | Edit a checklist item | write, destructive | `update_checklist_item`, `promote_checklist_item` |
| `update_issue` | Update issue | write, destructive |  |
| `comment_issue` | Comment on issue | write |  |
| `board_read` | Read boards and sprints | read | `list_boards`, `get_board`, `list_sprints` |
| `issue_placement_write` | Place an issue on boards and sprints | write, destructive | `add_issue_to_board`, `remove_issue_from_board`, `set_card_rank`, `add_issue_to_sprint`, `remove_issue_from_sprint` |
| `project_settings_read` | Read project issue settings | read | `list_issue_fields`, `get_status_usage` |
| `issue_field_write` | Edit custom issue fields | write, destructive | `create_issue_field`, `update_issue_field`, `reorder_issue_fields`, `add_issue_field_option`, `update_issue_field_option`, `reorder_issue_field_options` |
| `issue_field_delete` | Delete a custom field or option | write, destructive | `delete_issue_field`, `delete_issue_field_option` |
| `set_issue_custom_values` | Set issue custom field values | write, destructive |  |
| `issue_status_write` | Edit issue statuses | write, destructive | `create_issue_status`, `update_issue_status`, `reorder_issue_statuses` |
| `issue_status_remove` | Reassign and delete an issue status | write, destructive | `reassign_issue_status`, `delete_issue_status` |
| `board_write` | Create or edit a board | write, destructive | `create_board`, `update_board`, `set_board_columns` |
| `delete_board` | Delete board | write, destructive |  |
| `document_read` | Read documents and folders | read | `get_document`, `list_document_folders`, `list_document_revisions`, `get_document_revision` |
| `document_create` | Create a document or folder | write | `create_document`, `create_document_folder` |
| `document_folder_write` | Rename, move or archive a folder | write, destructive | `rename_document_folder`, `move_document_folder`, `archive_document_folder`, `restore_document_folder` |
| `document_delete` | Delete a document or folder | write, destructive | `delete_document`, `delete_document_folder` |
| `list_documents` | List documents | read |  |
| `document_write` | Edit, move or archive a document | write, destructive | `update_document`, `move_document`, `archive_document`, `restore_document`, `restore_document_revision` |
| `sprint_lifecycle` | Create, start or complete a sprint | write, destructive | `create_sprint`, `start_sprint`, `complete_sprint` |
| `sprint_write` | Edit a sprint | write, destructive | `update_sprint`, `carry_over_sprint_issues` |
| `delete_sprint` | Delete sprint | write, destructive |  |
| `bulk_update_issues` | Update issues in bulk | write, destructive |  |
| `issues_delete` | Delete issues | write, destructive | `delete_issue`, `bulk_delete_issues` |
| `issue_restore` | Restore an issue or its description | write, destructive | `restore_issue`, `restore_description_version` |
| `purge_issue` | Permanently erase issue | write, destructive |  |
| `move_issue` | Move issue to another project | write, destructive |  |
| `list_issue_comments` | List issue comments | read |  |
| `comment_write` | Edit a comment or react | write, destructive | `update_issue_comment`, `toggle_reaction` |
| `issue_item_delete` | Delete a comment or checklist item | write, destructive | `delete_issue_comment`, `delete_checklist_item` |
| `read_attachment` | Read attachment | read |  |
| `list_code_reviews` | List code reviews | read |  |
| `review_read` | Read a merge request | read | `get_code_review`, `get_code_review_commits`, `get_code_review_messages`, `get_code_review_message`, `get_review_merge_policy`, `list_review_issues`, `list_review_viewed_files` |
| `create_code_review` | Create merge request | write |  |
| `delete_code_review` | Delete code review | write, destructive |  |
| `review_write` | Change a merge request's status or reviewers | write, destructive | `set_code_review_status`, `set_code_review_reviewers`, `add_code_review_reviewer`, `remove_code_review_reviewer` |
| `review_participate` | Take part in a code review | write | `reply_code_review`, `set_my_review_status`, `set_review_file_viewed`, `finish_review_work`, `resume_review_work` |
| `merge_code_review` | Merge code review | write, destructive |  |
| `review_diff_read` | Read a merge request's changes | read | `get_review_outline`, `get_code_review_changes`, `get_code_review_diff`, `get_review_patch` |
| `agent_run_write` | Start or finish an agent run | write | `start_agent_run`, `finish_agent_run` |
| `ask_human` | Ask person who started the run | write |  |
| `pipeline_read` | Read pipelines, runs, logs and tests | read | `list_pipelines`, `list_pipeline_runs`, `get_pipeline_run`, `get_step_logs`, `get_run_logs`, `get_run_tests` |
| `environment_read` | Read environments and deployments | read | `list_environments`, `list_deployments`, `get_deployment`, `get_deployment_changes`, `compare_environments`, `get_service_declaration`, `list_clusters`, `list_namespace_options` |
| `run_pipeline` | Run pipeline | write, destructive |  |
| `deploy_service` | Deploy service | write, destructive |  |
| `approve_deployment` | Approve deployment | write, destructive |  |
| `branch_read` | Read branches and tags | read | `list_branches`, `get_branch`, `list_refs` |
| `delete_branch` | Delete branch | write, destructive |  |
| `merge_branch` | Merge branch without review | write, destructive |  |
| `rebase_branch` | Rebase branch | write, destructive |  |
| `commit_read` | Read commit history and compare refs | read | `list_commits`, `list_file_commits`, `compare_refs` |
| `read_repo_file` | Read repository file | read |  |
| `list_repo_files` | List repository directory | read |  |
| `search_repo_files` | Search repository files by path | read |  |
| `search_repo_code` | Search repository code | read |  |
| `find_symbol` | Find symbol definition | read |  |
| `blame_repo_file` | Blame repository file | read |  |
| `get_commit_diff` | Get commit diff | read |  |
| `get_commit_patch` | Get commit patch | read |  |
| `repository_read` | Read a repository | read | `get_repository`, `get_repository_url` |
| `pipeline_run_control` | Cancel or rerun a pipeline run | write, destructive | `cancel_pipeline_run`, `rerun_pipeline_run`, `rerun_step` |
| `commit_repo_files` | Commit files to repository | write, destructive |  |
| `service_read` | Read a service's state and previews | read | `get_service_operations`, `get_service_operation`, `get_service_pods`, `get_service_logs`, `preview_deployment`, `preview_rollback` |
| `rollback_service` | Roll back service | write, destructive |  |
| `service_control` | Scale or restart a service | write, destructive | `scale_service`, `restart_service` |
| `promote_environment` | Promote between environments | write, destructive |  |
| `package_read` | Read packages | read | `list_packages`, `list_package_versions`, `list_package_files`, `get_package_download_url` |
| `list_secrets` | List secret names | read |  |
| `delete_secret` | Delete secret | write, destructive |  |
| `update_environment_config` | Replace environment config | write, destructive |  |
| `create_environment` | Create environment | write |  |
| `todo_read` | Read my to-do list | read | `list_todo`, `list_todo_history` |
| `todo_write` | Add, tick or reorder to-do items | write | `create_todo`, `complete_todo`, `reopen_todo`, `reorder_todo`, `convert_todo_to_issue` |
| `update_todo` | Update to-do | write, destructive |  |
| `delete_todo` | Delete to-do | write, destructive |  |
| `time_read` | Read time entries and the timer | read | `list_time_entries`, `get_current_timer` |
| `time_write` | Log time or run the timer | write | `log_time`, `start_timer`, `pause_timer`, `resume_timer` |
| `update_time_entry` | Update time entry | write, destructive |  |
| `delete_time_entry` | Delete time entry | write, destructive |  |
| `call_read` | Read a call transcript or analysis | read | `read_call_transcript`, `read_call_analysis` |
| `search_knowledge` | Search team knowledge | read |  |
| `get_entity_context` | Get full context of an item | read |  |
| `get_thread` | Get conversation thread | read |  |
| `list_related` | List related items | read |  |
| `find_by_reference` | Find by key or reference | read |  |
| `explain_code_history` | Explain code history | read |  |

</details>

The live list, with full descriptions and annotations, is what your client receives from `tools/list` after sign-in.

### Example prompts

- "Show my open issues in project WEB, highest priority first."
- "Create an issue in WEB: the export button does nothing in Safari. Assign it to me."
- "Summarize merge request #128 and list the unresolved threads."
- "Find where `OrderTotal` is defined and who changed it last."
- "Why did the last pipeline run on main fail?"
- "What would change if I deployed the latest build to staging? Show the preview first."
- "What did the team decide about the release schedule? Link the sources."

## Permissions and security

**The assistant acts as you.** It signs in with your Code4 account and gets exactly your permissions. It sees the organizations, projects, documents and chats you can see, and nothing else. Knowledge search results are filtered by your permissions before the search runs.

**Tools say what they do.** Every tool carries MCP annotations:

- Read-only tools, almost half of them, are marked `readOnlyHint`.
- Tools that deploy, roll back, merge or rebase, delete, commit to a branch, run pipelines, delete secrets, delete or bulk-edit issues, change a project's visibility or move an issue to another project are marked `destructiveHint`.
- So are tools that overwrite or remove existing content, even when the change can be restored from history: editing an issue, a document or a comment, replacing a list of reviewers or parents, removing a link or a watcher, archiving, closing a review, moving a document.
- Tools that only add data or set a state mark (create, comment, log time, mark done or viewed, reorder) are not destructive.
- `create_repository` is marked `openWorldHint`: with `importUrl` the Code4 server clones a repository from the external address you give, and with `importMirror` keeps fetching from it. All other tools are marked `openWorldHint: false`: they only call the Code4 API.

**Your client decides when to ask you.** Code4 does not add a confirmation step of its own for MCP clients. Clients such as Claude, ChatGPT, Cursor and VS Code use the annotations and your client settings to decide which calls need your approval. Review your client's approval settings before you let it run destructive tools without asking.

**What Code4 enforces regardless of the client.**

- No tool takes a password, a token or a secret value. Secret values cannot be read or written through the server: tools return secret names only, and you enter a value in the Code4 app. A repository that needs a login is imported in the Code4 app as well. Logs are masked, but a step that prints a transformed secret can still expose it.
- Moving a document or a folder to a place with different viewers is only previewed until the call is repeated with an explicit confirmation.
- Protected environments apply to the assistant the same way they apply to you: a deploy needs your deploy permission and waits for approval where the environment requires it. If you are an approver, the assistant can cast your vote, and that tool is marked `destructiveHint`.
- Merging a merge request checks the branch protection rules, such as required approvals.

**Two tools bypass branch protection.** Committing files to a branch and merging one branch into another write to the branch directly, without checking its protection rules or review. Both are marked `destructiveHint`. Keep your client's approval on for them, or turn them off in your client if you do not need them.

**Project rules are conventions, not permissions.** Your organization and projects can keep rules and skills for coding agents. Any project member can write them, so they describe how to work but never authorize actions you did not ask for.

**Revoke access at any time.** In Code4, open **Preferences → AI Integrations → AI clients**, open the **...** menu of the client and choose **Revoke**. It loses access immediately, and open connections are closed. **Restore** in the same menu brings it back; the client then needs to sign in again. You can also end sign-in sessions under **Preferences → Security & Access**.

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Data handling

- **Your assistant receives what the tools return.** When a tool runs, its result goes to your AI client and, through it, to the model provider your client uses. That provider's terms apply to this data. Connect only clients you trust with your project data.
- **The MCP server keeps no copy of tool results.** It forwards each call to the Code4 API with your sign-in token. It keeps only short-lived fingerprints of the issue and document text it last showed you, so that your assistant's edits merge with teammates' live edits instead of overwriting them. Request logs contain the time, the request path and the client's user agent, not request or response bodies.
- **What Code4 records about AI clients:** which clients you connected (the name each client gave itself, first and last use), how many tool calls each client made, and which changes AI clients made in your name, without the content of the request. AI activity records are kept for 13 months.
- **Call transcripts.** Transcripts and summaries exist only for calls where AI analysis was turned on, and everyone in such a call sees a notice that it is transcribed. The assistant reads only the calls your account can see.

Details: [Privacy Policy](https://code4.space/privacy/) and [Terms of Service](https://code4.space/terms/).

## Troubleshooting

**The browser does not open, or the client says it needs authentication.**
Start the sign-in from the client: `/mcp` → `c4` → Authenticate in Claude Code, `codex mcp login c4` in Codex, **Connect** or **Authenticate** next to the server in editors.

**"Access for this client was revoked."**
Someone revoked this client. Open **Preferences → AI Integrations → AI clients**, choose **Restore** in the client's **...** menu, then sign in again from the client.

**Claude cannot finish connecting.**
Edit the connector, open **Advanced settings → OAuth client** and choose **Register automatically**.

**Sign-in fails at client registration.**
Your client may not be supported yet. Write to support@code4.space with the client name and version.

**The agent does not find the tools.**
Restart the client or start a new conversation. If you added the server by hand and use the commands from Code4, check that the server is named `c4`.

**VS Code reports too many tools.**
Code4 lists 112 tools, under VS Code's limit of 128 per request. With other servers connected the total can exceed it: open **Configure Tools** in the chat view and turn off the tools you do not need.

**Cline shows a 405 error.**
Set `"type": "streamableHttp"` in `cline_mcp_settings.json`.

**A personal access token in a header does not work.**
That is expected. The MCP server accepts only OAuth sign-in.

**Results are missing.**
The assistant sees only what your account can see. Check that you are a member of the project, and name the organization if you belong to several.

## Support

Email [support@code4.space](mailto:support@code4.space) or use the [contact page](https://code4.space/contact/). Include your client name and version and the time of the problem. Never send your password or tokens.

## Files in this repository

| File | Used by |
|---|---|
| `server.json` | [MCP Registry](https://registry.modelcontextprotocol.io) entry `space.code4/mcp` |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code plugin and plugin marketplace |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) package for ChatGPT, Codex and Cursor |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `llms-install.md` | Install notes for Cline and other agents that set up servers themselves |
| `icons/` | Code4 icons in SVG and PNG |

This repository contains configuration and documentation only. The files are under the [MIT License](LICENSE). Code4 and the Code4 logo belong to Code4 Space, Inc.
