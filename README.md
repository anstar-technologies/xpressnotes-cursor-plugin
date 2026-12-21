# XpressNotes for Cursor

Work with your [XpressNotes](https://xpressnotes.com) notes, to-dos, and diary entries without leaving Cursor.

This plugin connects Cursor to the XpressNotes MCP server at `https://api.xpressnotes.com/mcp`. It contains no scripts, hooks, or secrets.

## Set up

1. Install the plugin.
2. Open the `xpressnotes` MCP server in Cursor and sign in with your XpressNotes account. If you don't have one, create a free account at [xpressnotes.com](https://xpressnotes.com).
3. Approve access. Access is read-only unless you tick **Allow editing**.

There are no API keys or environment variables to set.

## Try it

- "Find my notes about the product launch and summarize the open decisions."
- "Save this design decision as a note in my Work notebook."
- "Turn these TODO comments into a checklist in XpressNotes."

## Tools

| Tool | What it does | Needs editing |
|---|---|---|
| `search_notes` | Search notes by keyword | No |
| `get_note` | Open a note | No |
| `list_notebooks` | List notebooks | No |
| `list_diaries` | List diaries | No |
| `create_note` | Create a note, checklist, or diary entry | Yes |
| `update_note` | Add to or rewrite a note | Yes |
| `delete_note` | Move a note to Trash, where it can be restored | Yes |
| `upload_file` | Start a file upload to a note | Yes |
| `complete_file_upload` | Finish a file upload | Yes |

Reading works on every XpressNotes plan. Editing is available on plans that include it. Usage counts toward a monthly limit.

## Privacy

- You sign in on XpressNotes. Cursor never sees your password.
- Locked notes are matched by title only, and their content is never shared.
- Notes created or edited through the plugin are tagged "AI".
- Review activity or disconnect at any time from **Apps & devices** in XpressNotes.

[Privacy Policy](https://xpressnotes.com/privacy) · [Terms](https://xpressnotes.com/terms) · [Help](https://xpressnotes.com/help) · [Contact](https://xpressnotes.com/contact)

## License

[MIT](LICENSE). This covers the plugin files in this repository. The XpressNotes service is covered by its own terms.

## Claude

The Claude version of this plugin is at [anstar-technologies/xpressnotes-claude-plugin](https://github.com/anstar-technologies/xpressnotes-claude-plugin).
