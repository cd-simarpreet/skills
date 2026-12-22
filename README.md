# InsideFi skill

A skill that teaches an AI tool (Claude, Claude Code, ChatGPT, Cursor, Codex and others) to use the InsideFi connector well: to analyse an InsideFi workspace's visitors, funnels, campaign results and reports, to read its pages, quizzes, campaigns, split tests, domains and audit log, to work with its leads, and to run its campaigns and split tests.

The skill is words only. It holds no script, no key and no customer data. The connector does the work, and InsideFi's API decides what each call may do, by the level of the token it was made with. Without the skill an AI tool can still use the connector safely; it only uses it less well.

## What this version does

Version 1.5 reads and analyses, and works with leads: lists, details, status, tags, notes, duplicates and test leads. It reads pages (as an outline of their sections), quizzes, campaigns and split tests, and each one's visitor analytics, and it matches InsideFi's campaigns to an ad network's by the ids both hold. It builds pages and quizzes and publishes them, and it runs campaigns and split tests (create, launch, pause, change and decide), saves a campaign's ad spend and sets a project's tracking. Each change visitors see happens only after a check the person has seen. It reads a workspace's domains, their DNS records and the audit log. For an admin's connection, in a workspace whose admins allow it, it also adds a domain, moves, archives or deletes one, and changes its DNS records, each after a check the person has seen. Claude and ChatGPT connect with one click, and a connection made that way can have its level raised later, up to what the workspace's admins allow AI tools.

## Install

You need two things: the connector, and the skill.

**1. The connector.** Its address is `https://mcp.insidefi.net/mcp`. There are two ways to connect it.

_Sign in with InsideFi, in one click._ In Claude's or ChatGPT's connector settings, add a custom connector with the address above. Sign in to InsideFi when asked, pick the workspace, and approve: the AI tool gets everything your role and the workspace's AI limit allow there. There is no token to copy. In Claude Code, run `claude mcp add --transport http --scope user insidefi https://mcp.insidefi.net/mcp`, then sign in from `/mcp`. You can see each connected AI tool, raise its level or disconnect it in InsideFi under Account, Connected AI tools.

_An API token, sent as a header._ In InsideFi, make an API token under Settings, API tokens. The level you pick there is what the AI tool can do: reading, building drafts, or also publishing (publishing is always picked together with building). Then add the connector to an AI tool that can send the token as a header:

- **Claude Code:** `claude mcp add --transport http --scope user insidefi https://mcp.insidefi.net/mcp --header "Authorization: Bearer <your token>"`
- **Cursor, Codex and other tools:** add an HTTP MCP server with the address `https://mcp.insidefi.net/mcp` and the header `Authorization: Bearer <your token>`.

**2. The skill**, depending on your AI tool:

- **Claude (web, desktop, phone):** download `insidefi-skill.zip` from this repository's latest release, then in Claude open Plugins, click Add, then Upload plugin, and pick the file.
- **Claude Code:** `/plugin marketplace add cd-simarpreet/skills`, then `/plugin install insidefi@insidefi`.
- **Cursor, Codex and other tools that read skills:** `npx skills add cd-simarpreet/skills`.

The step-by-step guide for each AI tool is at https://insidefi.net/connect/guide. A copy does not update itself. The connector tells the AI when a newer version of the skill exists, and the AI tells you once.

## Where this is written

This repo is a published copy. The skill is written and reviewed elsewhere by InsideFi, and each release replaces this repo's contents with the new version. A pull request here is read as a suggestion: if we take it, it is made at the source and comes out with the next release.

To report a security problem, see [SECURITY.md](SECURITY.md).

## Licence

MIT. See [LICENSE](LICENSE).
