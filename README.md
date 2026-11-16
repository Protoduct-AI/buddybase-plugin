# buddybase plugin

Connects your agent to [buddybase](https://mcp.buddybase.protoductai.com/docs), a small personal database you fill from chat, through buddybase's hosted MCP server at `https://mcp.buddybase.protoductai.com/mcp`.

This plugin works in Cursor and Grok Bot. It contains one MCP server and two skills (`get-started`, and `copy-from-apps` for bringing records from Hachimo, Ledgie, Hearth, Fracta or Lore into buddybase when you ask). It has no commands, hooks or local code.

## Requirements

- A ProtoductAI account.
- A paid buddybase plan may be required. If your account needs one, every tool except `get_access_status` returns a short message saying so.

## Connect

1. Install the plugin from the marketplace.
2. When the agent first calls buddybase, a sign-in page opens. Sign in with your ProtoductAI account and approve access. buddybase uses OAuth 2.1 with PKCE and dynamic client registration, so there is no API key to paste.
3. To disconnect, remove the plugin.

## Try it

- "Start a buddybase expense tracker."
- "Save to buddybase: lunch 1200 yen today."
- "How much did I spend this month in buddybase?"

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `list_collections` | List your collections with record counts | No |
| `apply_template` | Set up a collection from a template (expenses, vocabulary, health log, or a copy of another ProtoductAI app's records) | Yes |
| `create_collection` | Create a collection with your own fields | Yes |
| `update_collection` | Rename a collection or add and change its fields | Yes |
| `save_record` | Save one record (a copy from another app is updated in place, not duplicated) | Yes |
| `update_record` | Change values of one record | Yes |
| `delete_record` | Delete one record (kept in the history and can be restored) | Yes |
| `query_records` | Filter, sort and total records | No |
| `history` | Show who changed what and when | No |
| `undo_change` | Undo a change from the history | Yes |
| `list_things` | List the things your records are about (shops, people, words) | No |
| `get_thing` | Show one thing and all its records | No |
| `suggest_same` | Suggest names that may be the same thing | No |
| `merge_things` | Merge two things you confirmed are the same | Yes |
| `separate_things` | Split two things you say are different | Yes |
| `suggest_links` | Suggest related records from the same day | No |
| `link` | Link two records or things | Yes |
| `unlink` | Remove a link | Yes |
| `list_links` | List what is linked to a record or thing | No |
| `get_access_status` | Check whether the hosted connection is available to you | No |

## Privacy

buddybase only reads and writes the collections and records in your own account. It does not access your email, calendar, files or chat history, and it cannot send messages or change other services. Every change is kept in a history so it can be undone.

- Privacy policy: https://mcp.buddybase.protoductai.com/privacy
- Terms: https://mcp.buddybase.protoductai.com/terms
- Support: https://mcp.buddybase.protoductai.com/support (support@protoductai.com)

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository, not the buddybase service.
