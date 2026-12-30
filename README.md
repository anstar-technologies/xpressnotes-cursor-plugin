# XpressNotes for Cursor

Work with your [XpressNotes](https://xpressnotes.com) notes, to-dos, and diary entries without leaving Cursor.

This plugin connects Cursor to the XpressNotes MCP server at `https://api.xpressnotes.com/mcp`. It contains no scripts, hooks, or secrets.

## Set up

1. Install the plugin.
2. Open the `xpressnotes` MCP server in Cursor and sign in with your XpressNotes account. If you don't have one, create a free account at [xpressnotes.com](https://xpressnotes.com).
3. Approve access. Access is read-only unless you tick **Allow editing**. Sharing has its own box, **Allow sharing**, and is also off by default.

There are no API keys or environment variables to set.

## Try it

- "Find my notes about the product launch and summarize the open decisions."
- "Save this design decision as a note in my Work notebook."
- "Turn these TODO comments into a checklist in XpressNotes."

## Tools

38 tools in three groups. You decide which groups to allow when you approve access.

### Reading (always on)

| Tool | What it does |
|---|---|
| `search_notes` | Search notes by keyword |
| `list_notes` | List notes |
| `get_note` | Open a note |
| `list_notebooks` | List notebooks |
| `list_diaries` | List diaries |
| `list_tags` | List tags |
| `list_reminders` | List reminders |
| `list_trash` | List what is in Trash |

### Editing (needs **Allow editing**)

| Tool | What it does |
|---|---|
| `create_note` | Create a note, checklist, or diary entry |
| `update_note` | Add to or rewrite a note |
| `edit_note_text` | Change specific text and leave the rest of the note as it is |
| `set_done` | Mark a to-do or checklist item as done or not done |
| `delete_note` | Move a note to Trash |
| `add_page` | Add a page to a note |
| `rename_page` | Rename a page |
| `remove_page` | Remove a page from a note |
| `upload_file` | Start uploading an image, video, or file to a note |
| `complete_file_upload` | Finish an upload |
| `create_notebook` | Create a notebook |
| `update_notebook` | Rename a notebook or change its icon |
| `delete_notebook` | Move a notebook to Trash |
| `create_diary` | Create a diary |
| `update_diary` | Rename a diary or change its settings |
| `delete_diary` | Move a diary and its entries to Trash |
| `set_pinned` | Pin or unpin a note, notebook, or diary |
| `set_favorite` | Add to or remove from Favorites |
| `set_reminder` | Set or change a reminder on a note or checklist item |
| `pause_reminder` | Pause or resume a reminder |
| `remove_reminder` | Remove a reminder |
| `restore_from_trash` | Restore a note, notebook, or diary from Trash |

Deleted notes, notebooks, and diaries go to Trash, where they can be restored.

### Sharing (needs **Allow editing** and **Allow sharing**)

| Tool | What it does |
|---|---|
| `list_shared` | List what you are sharing |
| `get_share_info` | See how an item is shared |
| `share_publicly` | Create a public link |
| `share_by_email` | Share with specific people by email |
| `share_with_company` | Share with everyone at a company, by email domain |
| `remove_share_recipients` | Stop sharing with specific people |
| `remove_share_company` | Stop sharing with a company |
| `unshare` | Stop sharing an item completely |

Reading works on every XpressNotes plan. Editing and sharing are available on plans that include them. Usage counts toward a monthly limit.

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
