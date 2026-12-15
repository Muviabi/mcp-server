# Muvia MCP server

Connect Claude, ChatGPT, Visual Studio Code and any other MCP client to
[Muvia](https://muviabi.com), the data platform for business intelligence, AI and industrial data.

Your assistant reads your Muvia projects and proposes changes **as you**: within your role, in the
company you choose, with the permissions you grant on Muvia's consent page. It never sees your
password, and every change it proposes waits for a person to approve it in Muvia, unless your
administrator lets a kind of change apply at once.

```
https://api.muviabi.com/mcp/v1/
```

This repository holds the server's public description: how to connect, what it can do, and the
`server.json` it is listed with on the [MCP Registry](https://registry.modelcontextprotocol.io)
as `com.muviabi/muvia`. The server itself is hosted by Muvia; there is nothing to install.

## Before you start

- **A Muvia account.** You connect as yourself, with the second factor if your company asks
  for it.
- **The AI connectors module** in your company's plan. If it is missing, ask your Muvia contact.
- **The administrator's switch.** An administrator turns it on in *Settings → AI connectors →
  Enable AI connectors*.
- **An admitted assistant.** By default a company admits the assistants Muvia has verified:
  Claude, Claude Code, ChatGPT and Visual Studio Code. An administrator can admit others on the
  same page.

## Connect

| Assistant | How |
| --- | --- |
| **Claude** (claude.ai, Desktop) | *Settings → Connectors*: add Muvia from the directory, or *Add custom connector* with the address above. Leave the OAuth client fields empty, press *Connect*. |
| **Claude Code** | `claude mcp add --transport http muvia https://api.muviabi.com/mcp/v1/`, then `/mcp` → *muvia* → *Authenticate*. |
| **ChatGPT** | *Settings → Apps and connectors*, turn on developer mode, create a connector with the address above and OAuth. |
| **Visual Studio Code** | Command palette → *MCP: Add Server* → *HTTP*, paste the address, sign in to Muvia when asked. |
| **Others** (Cursor, Codex, Gemini, Copilot…) | Add a remote MCP server with the address above and OAuth. Your administrator must admit *All registered assistants* or pick the client by name. |

Every client ends on Muvia's consent page: sign in, check the company, tick the permissions,
press *Allow*. Then ask: *"Who am I on Muvia?"*

More detail, with screenshots, in the guide:
[muviabi.com/en/agents/connect](https://muviabi.com/en/agents/connect).

## Permissions

| Permission | Scope | What it allows |
| --- | --- | --- |
| Read | `muvia.read` | Projects, signals, events and counters, alarms, flows, analyses, dashboards and documents. |
| Write proposals | `muvia.write` | Dashboards, analyses, event types, notes, flow runs, functions and project changes, as proposals. |
| SQL reads | `muvia.sql` | Read-only SQL on a project's Data Lake. |
| Nodes and tags | `muvia.nodes` | Declare tags and edit a node's configuration (Muvia Industrial). Always unticked at first. |
| Data sources | `muvia.sources` | Connect and edit sources and loads. Always unticked at first. |
| Alarm notifications | `muvia.alarms` | Channels, subscriptions, taking alarms in charge. Always unticked at first. |
| Administration | `muvia.admin` | Act as an administrator where the company allows it. Offered to administrators only. |

The page offers only what your role may give. Each tool is annotated as read-only or not, and
as destructive or not, so your assistant can ask before it writes.

## What to ask

- *"List my Muvia projects, then show which dashboards and datasets the first one has."*
- *"Show the last week of the main signal of my first project and tell me which alarms fired."*
- *"Create a dashboard with the daily trend of that signal and a table of the last alarms."*
  The assistant answers with a link to approve the proposal in Muvia.
- *"Which flows failed this week, and why?"*
- *"Which stops did line 1 have yesterday, how long did each last, and which have no note yet?"*

## Manage and revoke

You see and revoke your connections in Muvia under *Settings → AI connectors*. An administrator
sees every connection of the company, can revoke any of them and can switch the connectors off.
Every call is recorded in Muvia's audit log.

## Privacy and security

- [Privacy notice of Muvia's AI connectors](https://muviabi.com/en/privacy/ai-connectors)
- Never paste a password, a token or a key into the assistant: access goes through Muvia's
  sign-in, with OAuth 2.1 and PKCE.
- To report a security issue, write to support@muviabi.com.

## Support

support@muviabi.com · [muviabi.com](https://muviabi.com) ·
[developers.muviabi.com](https://developers.muviabi.com)

Muvia is made by Superduck S.r.l.
