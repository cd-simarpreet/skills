# InsideFi skill

A skill that teaches an AI tool (Claude, Claude Code, Cursor, Codex and others) to use the InsideFi connector well: to analyse an InsideFi workspace's visitors, funnels, campaign results and reports, to read its pages, quizzes, campaigns and split tests, to work with its leads, and to run its campaigns and split tests.

The skill is words only. It holds no script, no key and no customer data. The connector does the work, and InsideFi's API decides what each call may do, by the level of the token it was made with. Without the skill an AI tool can still use the connector safely; it only uses it less well.

## What this version does

Version 1.3 reads and analyses, and works with leads: lists, details, status, tags, notes, duplicates and test leads. It reads pages (as an outline of their sections), quizzes, campaigns and split tests, and each one's visitor analytics, and it matches InsideFi's campaigns to an ad network's by the ids both hold. It builds pages and quizzes and publishes them, and it runs campaigns and split tests (create, launch, pause, change and decide), saves a campaign's ad spend and sets a project's tracking. Each change visitors see happens only after a check the person has seen.

## Install

You need two things: the connector, and the skill.

**1. The connector.** In InsideFi, make an API token under Settings, API tokens. The level you pick there is what the AI tool can do: reading, building drafts, or also publishing (publishing is always picked together with building). Then add the connector to an AI tool that can send the token as a header:

- **Claude Code:** `claude mcp add --transport http --scope user insidefi https://mcp.insidefi.net/mcp --header "Authorization: Bearer <your token>"`
- **Cursor, Codex and other tools:** add an HTTP MCP server with the address `https://mcp.insidefi.net/mcp` and the header `Authorization: Bearer <your token>`.

Adding it from Claude's or ChatGPT's connector settings needs sign-in with InsideFi, which is coming.

**2. The skill**, depending on your AI tool:

- **Claude Code:** `/plugin marketplace add cd-simarpreet/skills`, then `/plugin install insidefi@insidefi`.
- **Cursor, Codex and other tools that read skills:** `npx skills add cd-simarpreet/skills`.

A copy does not update itself. The connector tells the AI when a newer version of the skill exists, and the AI tells you once.

## Where this is written

This repo is a published copy. The skill is written and reviewed elsewhere by InsideFi, and each release replaces this repo's contents with the new version. A pull request here is read as a suggestion: if we take it, it is made at the source and comes out with the next release.

To report a security problem, see [SECURITY.md](SECURITY.md).

## Licence

MIT. See [LICENSE](LICENSE).
