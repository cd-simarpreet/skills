# Changelog

One entry for each release. The newest is first.

## 1.5.13

A page that cannot be drawn now says whether waiting will help.

- "page drawing is busy" means many pages are being drawn at once: try again in a minute.
- "page drawing is unavailable" means page drawing is not working on InsideFi's side: try once more after a minute, then stop and tell the person. It used to say "try again shortly" for both, even when no retry could work.
- `preview_page`'s note on missing pictures says the same: one more try, not many.
- `building` section 7 covers both cases.

## 1.5.12

Signing in asks one thing less.

- The sign-in screen no longer offers Full access or Read only. Approving gives the AI tool everything the person's role and the workspace's AI limit allow; the README says so.

## 1.5.11

An AI tool can now email a report's file to its person, and exports have their own tick.

- `export_report`: a CSV of a saved report or of a query, emailed to the person who made the connection, after its dry run and the person's yes.
- Exports need the new Exports tick. The file, its link and its job never reach the AI, and no other address can be named.
- `export_leads` follows the same rules, and also needs a connection that may read leads.
- A webhook that listens for `export.done` is a person's: a tool cannot set that event, or change an endpoint that has it.
- `going-live` has a section on exports.

## 1.5.10

One yes now runs one change, and four things the skill said are put right.

- A check token works once. A second call with the same token is refused with `stale` and `needs.reason: used`: read the item first, since the change may already be done.
- `auto_merge_duplicates` lists each group that would merge in its dry run, with its leads and its winner, up to 50 a run. The merge takes exactly those groups, and is refused if one changed or another joined them since.
- `rotate_webhook_secret`: the old secret keeps working for 24 hours beside the new one. The skill used to say it stops at once. A second rotation inside that time ends the first secret at once.
- `change_workspace_settings` takes the workspace's `version` from `check_workspace_settings`, so a connection with only the Workspace settings tick can finish the change.
- A tool refuses a field it does not take, by name, with `bad_input`. A misspelt field used to be dropped without a word.

## 1.5.9

A workspace now starts at the AI limit's top level, so an admin's AI tool can change domains without an admin switching it on first.

- `going-live` says the top level is where a workspace starts and that an admin can lower it. When the domain tools are not listed, the person is not an admin, or an admin lowered the limit.

## 1.5.8

An AI tool can now change what a domain's root answers, after its check.

- `change_domain` has a new action, `apex`, with `apexMode`: `redirect` sends the bare domain's visitors to the serving host, and `keep` leaves the root to its own records.
- Its check shows the root's own address records a redirect writes over, and says that changing back does not bring them back. It also says when the redirect would stop the domain's email, when a `keep` leaves the root with no address, and when the review of the domain's old records is still to come.
- A root that serves the pages itself still cannot change. The workspace's admins are told of each change of the mode.
- `going-live` has a section on the root's mode.

## 1.5.7

An AI tool can now rename the workspace or change its timezone, each after its check.

- `change_workspace_settings` renames the workspace or changes its timezone; `check_workspace_settings` checks it first, and says that a new timezone moves every report, spend day and insight.
- It takes the new Workspace settings tick: an admin's connection, in a workspace at the AI limit's top level. The workspace's admins are told.
- `get_workspace` now answers the workspace's `version`, which the change sends back.
- The workspace's address, icon, branding and AI limit stay in the app.
- `going-live` has a section on the workspace's name and timezone.

## 1.5.6

An AI tool can now change a connected integration, each change after its check.

- `change_integration` switches an integration on or off, sets its lead events, switches it for one project, or disconnects it. `check_integration` checks each, and names the campaigns whose conversions would stop.
- Each always needs its check, and the workspace's admins are told. It takes the new Integrations tick: an admin's connection, in a workspace at the AI limit's top level.
- Connecting one, choosing ad accounts, test sends and chat destinations stay in the app.
- `create_webhook` and `update_webhook` now name every variable a webhook body may use.
- `going-live` has a section on connected integrations.

## 1.5.5

An AI tool can now delete saved reports for good and email reports to members on a schedule, each after its check.

- `check_report` checks a delete or a schedule change, and gives the `checkToken`.
- `delete_report` deletes a saved report, view or segment for good. A segment's check names the reports and views that stop showing numbers.
- `schedule_report` sets up, changes, pauses, deletes or test-sends a report emailed on a calendar. Every recipient must be a member of the workspace; Slack, Teams and anyone else stay in the app.
- Each always needs its check and the publish level. The workspace's admins are told of a delete.
- `mark_insight` marks an insight acknowledged or dismissed.
- `get_report` lists the schedules too.

## 1.5.4

An AI tool can now change a campaign's buyers, each after its check.

- `change_campaign_buyers` adds a buyer, sets how its answer to a lead's delivery reads as a result, sets its ids in the call platform, or links a result to its lead. `check_campaign` checks each, with `for` the same action and the same fields.
- Each one changes revenue, so each always needs its check and the publish level. The workspace's admins are told of a new buyer and of a linked result.
- `get_campaign` has a new part, `buyers`: each buyer with its delivery mapping, call ids and results tokens (never a token's value).
- A buyer's results token, importing results and turning calls on stay in the app.
- `going-live` says what each buyer change does.

## 1.5.3

An AI tool can now add a picture from a link.

- `add_image_from_link` adds a page image from a public https link the person gives, such as the logo on their own website. InsideFi's server fetches it and checks it as an upload is: PNG, JPEG or WebP, never SVG, up to 5 MB. A link to a private network is refused. 30 an hour for a workspace.
- `page-spec` and `building` say when to use it, and to use only a picture the person may use.
- The "check first" rule in the skill is shorter, and names deleting for good.

## 1.5.2

An AI tool can now delete things for good and move a page to another project, each after its check.

- `set_campaign_status` has a new action, `delete`. `check_campaign` checks it with `for` `delete`.
- `set_split_test_status` has a new action, `delete`. A running test stops splitting at once. `get_split_test` with part `start_checks` checks it with `for` `delete`.
- `set_page_status` has two new actions: `move`, with `toProjectId`, gives a page to another project, and `purge` deletes a deleted page for good. `check_page` checks both. A move is refused while a live campaign uses the page.
- A delete for good always needs its check and the publish level, even when no visitor sees it, and the workspace's admins are told in their bell.
- `going-live` has a new section, "Deleting for good", and `building` says what is special about a move and a purge.

## 1.5.1

An AI tool can now add a domain and move it to another project, each checked first.

- `add_domain` adds a root domain to a project, with the `checkToken` that `check_domain` answered for exactly that add.
- `check_domain` takes the add's own input (`projectId`, and `servingLabel` and `apexMode` if any). It then answers `add`: the serving host, how many of the plan's domains are used and allowed, and whether the domain will be the project's main address once live. It no longer answers `addInApp`.
- `change_domain` has a new action, `move`, which gives a domain to another project after its own `dryRun`.
- The workspace's admins are told in their bell of each add and each move.
- As for the other domain changes, an AI tool connected by signing in needs the workspace's AI limit at "Everything a member's role allows".

## 1.5.0

Fourteen more changes an AI tool can make, each checked first, and setup in one place.

- Leads: `delete_leads` (for good, an admin's connection only), `push_leads` (to a CRM a person connected), `export_leads` (a CSV emailed to the person; the AI never gets the file or its link), `set_dedupe_rule`, `group_duplicate_leads` and `auto_merge_duplicates`.
- Projects: `update_project` (name, vertical, favicon) and `archive_project`.
- Webhooks, for a token with the webhooks or admin scope: `create_webhook`, `update_webhook`, `delete_webhook`, `rotate_webhook_secret`, `test_webhook` and `redeliver_webhook`. A signing secret is never shown to the AI, and `export.done` is never set by a tool.
- Each of the fourteen takes its own `dryRun` first; its `checkToken` is for exactly that change, on that connection, for 15 minutes.
- Workspaces: `list_workspaces` and `switch_workspace`. A one-click connection moves between the workspaces its person connected it to, with no new sign-in. A switch holds in every chat until it is switched again, and each answer of a switched connection names its workspace.
- Domains: `change_dns_records` sets or deletes a handed-over domain's DNS records, or writes a mail template, after its own `dryRun`. The change runs only if it is still exactly what the dry run showed. For an AI tool connected by signing in, an admin first sets the workspace's AI limit to "Everything a member's role allows"; until then `check_domain` is not listed either.
- Domains: `change_domain` archives, restores or deletes a domain, or makes it its project's main address, after its own `dryRun`, which shows what stops answering there and what cannot be undone.
- The README says what one-click sign-in asks now (Full access or Read only), how to add the skill in Claude's apps, and where the setup guide is.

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
