# Queries

How to ask InsideFi's reports a question with `run_report_query`, `run_funnel` and `inspect_metric`. The examples show the parts of each question. If a name here differs from the tool's own input schema, the schema wins.

## Start with the catalog

Call `list_report_fields` before your first query. It answers every dimension, metric, filter operator and limit, with a description of each. Use only the keys it lists.

The dimensions today: `campaign`, `adset`, `ad`, `page`, `source`, `utmSource`, `utmMedium`, `utmCampaign`, `device`, `day`, `week`, `month`, `project`, `domain`, `quiz`, `quizAnswer`, `quizStep`, `splitVariant`, `event`, `country`, `state`, `city`, `browser`, `os`.

## The parts of a query

| Part                     | What it is                                                                                                                    |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `from`, `to`, `timeZone` | The window: dates, `to` being the last day counted, and the time zone that cuts the days. At most 400 days                    |
| `rows`                   | Up to 3 dimension keys. Rows nest in that order                                                                               |
| `metrics`                | Up to 8 metric keys                                                                                                           |
| `filters`                | `{ "match": "all" or "any", "conditions": [{ "ref", "field", "op", "value" }] }`, at most 20 conditions                       |
| `compare`                | `{ "mode": "prior_period" }`, `prior_year` or `none`: adds the change against the same length of time before                  |
| `sort`                   | `{ "by": "<metric>", "dir": "desc" }`                                                                                         |
| `limit`                  | How many rows, at most 1,000. The answer says how many rows it holds and whether there were more; the totals are always whole |

Filter operators by the field's type:

- text: `is`, `is_not`, `is_one_of`, `contains`
- number: `eq`, `gt`, `gte`, `lt`, `lte`, `between`
- date: `on`, `before`, `after`, `between`

Filter on a project, page, campaign or quiz by its id, which the list tools give.

## Money columns

`spend`, `cpl`, `revenue` and `roas` are filled only when `rows` is exactly `["campaign"]`, `["source"]` or `["project"]`. A query that asks for one is read in the workspace's time zone, whatever time zone it sent, and the answer says so: tell the person. `cpl` is spend over unique leads. Spend is there only when InsideFi holds it: pulled from the ad account, or typed into the app.

## Which number is which

| Metric               | What it counts                                                               |
| -------------------- | ---------------------------------------------------------------------------- |
| `visitors`           | Unique visitors who viewed a page, each counted once for the whole window    |
| `pageviews`          | Page views                                                                   |
| `leads`              | Unique leads: lead records, without test leads and merged duplicates         |
| `leadSubmitVisitors` | Lead submits: visitors who sent a lead form. Can differ from `leads`         |
| `cvr`                | Unique leads divided by visitors; at most 100%                               |
| `quizStarts`         | Quiz sessions started                                                        |
| `<event>Events`      | How many times that event happened, such as `ctaClickEvents`                 |
| `<event>Visitors`    | How many visitors did that event at least once, such as `phoneClickVisitors` |

Unique leads and lead submits can differ for the same campaign and day: a lead is saved only when the visitor gave the contact details the page asks for, duplicates are merged, test leads are left out, and a lead is stamped when it is saved while an event carries the time the browser sent it. Say which one you used.

## Worked queries

**Which campaigns brought leads last month, against the month before:**

```json
{
  "from": "2026-11-01",
  "to": "2026-11-30",
  "timeZone": "America/New_York",
  "rows": ["campaign"],
  "metrics": ["visitors", "leads", "cvr", "spend", "cpl"],
  "compare": { "mode": "prior_period" },
  "sort": { "by": "leads", "dir": "desc" },
  "limit": 20
}
```

It asks for money columns, so the days are the workspace's: say so if the person's time zone is another.

**One project, day by day:**

```json
{
  "from": "2026-11-01",
  "to": "2026-11-14",
  "timeZone": "America/New_York",
  "rows": ["day"],
  "metrics": ["visitors", "quizStarts", "leads", "cvr"],
  "filters": {
    "match": "all",
    "conditions": [
      { "ref": "A", "field": "project", "op": "is", "value": "<projectId>" }
    ]
  }
}
```

**Where leads come from, by source and device:** `"rows": ["source", "device"]`, `"metrics": ["visitors", "leads", "cvr"]`.

**Where a quiz loses people:** `"rows": ["quizStep"]`, `"metrics": ["quizStepViewVisitors", "quizAnswerVisitors"]`, filtered on `quiz` is `<quizId>`.

**How a split test's variants compare:** `"rows": ["splitVariant"]`, `"metrics": ["visitors", "leads", "cvr"]`, filtered on the page the test runs on.

## Funnels

`run_funnel` counts how many visitors did each step, in order. A visitor counts for a step only when it came after the step before it.

- `steps`: 2 to 8, each `{ "event": "<event name>", "label": "<optional>" }`. The event names are in `funnels.md`.
- `filters`: the same form as a query's; they apply to every step.
- `breakdown`: split the counts by `page`, `campaign`, `project`, `splitVariant` or `property.<name>` of the first step's event.
- `withinHours`: the most hours from the first step to the last, up to 2,160. No limit when left out.

```json
{
  "from": "2026-11-01",
  "to": "2026-11-30",
  "timeZone": "America/New_York",
  "steps": [
    { "event": "page_view" },
    { "event": "quiz_start" },
    { "event": "lead_submit", "label": "Became a lead" }
  ],
  "breakdown": "page"
}
```

## One number explained

`inspect_metric` takes a kind of item (`campaign`, `page`, `project`, `quiz` or `quizStep`), its id and one metric. It answers the number's trend, what contributed to it, a short note, the value in the compare window, and the basis it used. Use it when the person asks why a number moved.

## The home numbers, insights and saved reports

- `get_overview`: leads, conversion rate, visitors and quiz starts for the window, each with its trend, and a comparison with the period before or the year before. It can be narrowed to a project, a campaign or a source.
- `list_insights`: what InsideFi's detectors flagged, newest first, by status (`new`, `acknowledged`, `dismissed`) and severity (`info`, `warning`, `critical`), and the summary bullets.
- `get_report`: the workspace's saved reports, views and segments, and one report rendered. Use a saved report when one already answers the question: it is what the person's team looks at.
