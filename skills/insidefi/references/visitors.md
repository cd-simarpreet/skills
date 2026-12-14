# Visitor analytics

Four tools read what visitors did on pages, quizzes and campaigns. Each takes a `view`, the window as `from`, `to` (days, `YYYY-MM-DD`) and `timeZone`, and the ids of what it reads. Each answer starts with `window`, the days InsideFi really counted in the zone it really used, and with `windowNote` before it when that is not what you asked for.

## The views

**`get_project_analytics`** (a `projectId`):

| View        | What it answers                                                                  |
| ----------- | -------------------------------------------------------------------------------- |
| `summary`   | The project's number cards across its pages, against the window before           |
| `trend`     | Views and conversions a day; always the last 30 days                             |
| `pages`     | A row a page: visits, lead submits, conversions and a small trend                |
| `campaigns` | A row a campaign that sent visits in the window                                  |
| `report`    | The reporting tab's blocks; with `groupBy`, rows by the ad network's ids (below) |

**`get_page_analytics`** (a `projectId` and a `pageId`):

| View             | What it answers                                                                 |
| ---------------- | ------------------------------------------------------------------------------- |
| `summary`        | Visitors, conversions, conversion rate, and the share that finished the quiz    |
| `trend`          | Views and conversions a day                                                     |
| `conversions`    | One box an event, with its rate over visitors                                   |
| `quiz_funnel`    | How many sessions reached each quiz step and the lead form                      |
| `quiz_answers`   | How many visitors picked each option; typed answers are left out                |
| `breakdown`      | Sessions by source, device and country                                          |
| `events`         | Each event's visitors and total                                                 |
| `event_log`      | The events themselves, newest first, a page of rows at a time (`page`, `limit`) |
| `heatmap`        | Clicks per block for one published `version` and one `device`                   |
| `leads`          | Each lead submit with its answers, a page of rows at a time; reads leads        |
| `visitor_events` | Everything one visitor did, by `visitorId`; reads leads; it has no window       |

**`get_campaign_analytics`** (a `projectId`, and a `campaignId` for every view but `list`):

| View         | What it answers                                                                       |
| ------------ | ------------------------------------------------------------------------------------- |
| `list`       | Every campaign of the project with its money, and the project's totals                |
| `summary`    | The campaign's number cards, money included                                           |
| `trend`      | Views and conversions a day; always the last 30 days                                  |
| `funnel`     | The campaign's pages as funnel rows                                                   |
| `stages`     | Each stage (lander, offer, congrats) with its visitors and funnel sessions            |
| `events`     | Lead submits, phone clicks, call-to-action clicks and conversions                     |
| `dimensions` | The top states, sources and devices                                                   |
| `report`     | A row per value of `groupBy`: a place, a device, a UTM value, an ad id, a page, a day |
| `hourly`     | Views per weekday and hour                                                            |
| `visitors`   | The sessions behind a number, newest 200; reads leads                                 |

**`get_quiz_analytics`** (a `quizId`): `summary` (starts, the share that finished, lead submits, time to finish), `funnel` (sessions per step), `landers` (the pages it runs on, best first), `trend` (each quiz event a day) and `report` (the quiz screen's report: cards, traffic, each step with the choices picked when the level reads leads, outcomes and top pages).

## The window each view uses

- Most views count exactly the days asked, cut at the midnights of `timeZone`.
- The two `trend` views of projects and campaigns always count the last 30 days, whatever is asked: `windowNote` says so.
- `hourly` counts the shortest preset that ends today and holds `from` (3, 7, 14, 30 or 90 days).
- Views with money (`list` and `summary` of a campaign) cut days at the workspace's midnights, whatever zone is asked: `windowNote` says so, and `currency` names the money.

## Matching another system's campaigns

An ad network knows its own campaign and ad set ids, not InsideFi's campaign. Every visit from a link with the network's tracking text records both ids. So:

1. `get_campaign` gives the campaign's tracking text and the ad-account units its spend is mapped to. When `keysMissing` lists `network_ids`, its visits carry no network ids; when it lists `mapped_unit`, no unit's spend is mapped. Then ask the person which network campaign it is.
2. `get_campaign_analytics` with `view: report` and `groupBy: ad_campaign` (or `ad_set`) gives a row per network id: its key is the network's id, and `unknown` holds the visits that carried none. `get_project_analytics` with `view: report` and the same `groupBy` does it across the project.
3. To read one network campaign, narrow with `filters`, such as `ad_campaign:120210000000001`. Its lead number is `leadSubmits`: unique leads cannot be cut by a visit's ids. Such a read covers at most 10,000 visits; past that `complete` is false.

`filters` names identity keys and their values: `key:value`, several values joined by `|`, several keys joined by commas, as in `device:mobile,state:TX|FL`.

## The measures

Rows grouped by an identity (a place, a source, an ad id) count visits (`sessions`) and conversions; `rowsCount` says so. A conversion is a lead submit, a phone click, a form submit or a conversion event: it is not a lead. Answers name `leadSubmits`, `uniqueLeads` and `costPerUniqueLead` as they are, so a cost per lead always says which lead number it divides by.
