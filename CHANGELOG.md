# Changelog

One entry for each release. The newest is first.

## 1.4.0

One-click sign-in, a level that can be raised, and reading domains and the audit log.

- One-click sign-in from Claude and ChatGPT: add the connector in their connector settings and sign in to InsideFi, with no token to copy. The API token sent as a header still works.
- Raising a level: a connection made with one click can be raised in place. Claude asks the person itself; other AI tools get `level_too_low` with `needs.raiseLevel`, the app link where the person raises it. A token's level still cannot change.
- The workspace's AI limit: a workspace's admins can hold AI tools below a level. What it holds back is refused, and no raise helps.
- Domains: `list_domains`, `check_domain` and `list_dns_records` read a workspace's domains, a root domain before it is added, and a handed-over domain's records. Adding a domain and changing DNS records stay in the app.
- The audit log: `get_audit_log` says what changed, when, and by which person or token, for a connection an admin made with the audit log ticked.

## 1.3.1

- The error table names one more kind of refusal: a call that clashes with what is there (a path taken, a limit reached, a running test that needs a new run). It is refused with its code, and sending it again will not help.
- Words a read marks as outside text are sent back as plain text.
- The README says what this version does, and which AI tools can connect today.

## 1.3.0

Building pages and quizzes, for the connector's eighteen build tools.

- Pages: a draft from a page spec or a copy, changes by ref, SEO and tracking, pictures of the draft and its link in the app, earlier versions back into the draft.
- Quizzes: a draft from a starter, a copy or a whole file, the whole draft or an old version, a rename.
- Going live after a check: publishing, unpublishing, archiving, deleting and moving a page; publishing, rolling back and deleting a quiz.
- A new project, and saved reports, views and segments.
- Three more reference files: `building.md`, `page-spec.md` and `quiz-definition.md`.

## 1.2.0

Running campaigns and split tests, for the connector's thirteen more tools.

- Check first, then act: every change visitors see is checked, shown to the person, and sent with the check's token; an old check is refused as `stale`.
- Campaigns: drafts and copies, edits and alert rules, launch, pause, resume, archive and restore, page swaps and schedules, and where leads are sent.
- Split tests: create, change, start, pause, resume, end, restart, archive and decide.
- Spend saved day by day with the person's yes, and the cost per lead read from InsideFi; a project's tracking.
- A fourth reference file: `going-live.md`.

## 1.1.0

Reading everything, for the connector's thirteen more read tools.

- Visitor analytics: a project's, a page's, a campaign's and a quiz's views, each with the window it really used, and each measure by its exact name.
- Pages as an outline of sections, one section in full by its ref; quizzes, campaigns and split tests.
- Matching InsideFi's campaigns to an ad network's by keys both hold: the link's tracking text, the mapped ad-account units, and visits grouped by the network's campaign and ad set ids.
- Finding projects, members, domains and screens by name.
- A third reference file: `visitors.md`.

## 1.0.0

The first release, for the connector's analyse tools.

- Analysis: the home numbers, report queries, funnels, one number explained, insights and saved reports.
- Leads: lists without contact details, one lead in full, status, star, tags and notes, duplicate groups, and test leads.
- The general tools: finding any API route, and reading a route no other tool covers.
- Two reference files: `funnels.md` and `queries.md`.
