<p align="center"><img src="assets/logo.png" width="96" height="96" alt="FlatInbox"></p>

# FlatInbox for AI assistants

[FlatInbox](https://flatinbox.com) is free business email on your own domain, shared with your
team. This is its MCP server: connect it to your AI assistant and ask about your business mail.
The assistant can search your mail, read whole conversations and their attachments, and draft
replies that wait in FlatInbox for you to check.

```
https://flatinbox.com/mcp
```

It's a hosted server (Streamable HTTP). There's nothing to install and no API key: you sign in
with your FlatInbox account and choose which businesses the assistant may read.

## Connect it

| Assistant | How |
| --- | --- |
| Claude | Customize › Connectors, then FlatInbox, or add a custom connector with the address above. [Steps](https://flatinbox.com/help/ai-assistants#claude) |
| ChatGPT | On the web: Plugins › Add › Add custom MCP server, with the address above. [Steps](https://flatinbox.com/help/ai-assistants#chatgpt) |
| Gemini | On gemini.google.com: Settings › Connected Apps › Custom apps, with the address above. [Steps](https://flatinbox.com/help/ai-assistants#gemini) |
| Claude Code | `claude mcp add --transport http --scope user flatinbox https://flatinbox.com/mcp`, then `/mcp` › flatinbox › Authenticate |
| Grok Build (formerly Cursor) | Install this repository as a plugin, or add the address under MCP servers. |
| VS Code, Zed, Raycast and others | Add a remote MCP server with the address above. |

Then ask things like:

- "What did our supplier say about the last invoice?"
- "Which customer emails are still waiting on a reply?"
- "Read the PDF our accountant sent and list what they need from us."
- "Draft a reply to Marcus confirming his order ships Friday."

## What it can do

| Tool | What it does |
| --- | --- |
| `search` | Finds conversations by sender, subject, words and date. Read-only. |
| `fetch` | Reads a whole conversation. Read-only. |
| `read_attachment` | Reads a file attached to an email: PDFs, documents, spreadsheets, photos. Read-only. |
| `list_mailboxes` | Lists your businesses and the addresses you can read. Read-only. |
| `list_drafts` | Lists your drafts. Read-only. |
| `create_draft` | Writes a new email as a draft in your FlatInbox Drafts. |
| `draft_reply` | Writes a reply to a conversation, or a forward, as a draft. |
| `update_draft` | Changes a draft the assistant wrote. |
| `discard_draft` | Deletes a draft the assistant wrote. |
| `send_draft` | Sends a draft the assistant wrote, only if you turned sending on for it in FlatInbox (Settings › AI assistants), and never in bulk. |

The assistant sees only the mail you see in FlatInbox: your own address and shared ones such as
orders@, never a teammate's own mail. It can't delete or change your mail. One-time codes and
sign-in links stay hidden from it. Disconnect it any time in FlatInbox under Settings › AI
assistants, and it loses access at once.

Sign-in is OAuth 2.1 with PKCE. Clients can register with a client ID metadata document or by
dynamic client registration.

## In this repository

- `server.json`: the entry in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.flatinbox%2Fmail/versions/latest) (`com.flatinbox/mail`).
- `.cursor-plugin/plugin.json` and `mcp.json`: the Grok Build plugin.
- `assets/`: the logo.

The server itself runs at flatinbox.com; its code isn't here.

## Help

- Guide: https://flatinbox.com/help/ai-assistants
- Privacy: https://flatinbox.com/privacy
- Terms: https://flatinbox.com/terms
- Support: support@flatinbox.com
