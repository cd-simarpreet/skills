# Funnels

How an InsideFi funnel is put together, what each step records, and how to find where it loses visitors.

## The parts

| Part     | What it is                                                                                                                                                |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project  | A group of pages and campaigns, usually one offer or one brand                                                                                            |
| Page     | A landing page, a quiz page or a thank-you page, with its own address                                                                                     |
| Quiz     | Questions a visitor answers step by step. It belongs to the workspace and is placed on a page                                                             |
| Campaign | InsideFi's tracking link and the pages it serves, in order. Ads point at the link. Each visit carries the ad network's ids when the network fills them in |
| Lead     | A visitor who sent the contact details a page asks for. Duplicates are grouped, and test leads are left out of reports                                    |

A typical funnel: an ad sends a visitor to a campaign's link, which shows its first page. The visitor starts the quiz on it, answers its steps, sends their details, and lands on a thank-you page.

## What each step records

Every visit leaves events. These are their names, for `run_funnel` and for the `event` dimension:

| Event            | What happened                       |
| ---------------- | ----------------------------------- |
| `page_view`      | A page was shown                    |
| `cta_click`      | A call-to-action button was clicked |
| `page_click`     | A click on the page                 |
| `page_scroll`    | The visitor scrolled the page       |
| `page_time`      | Time spent on the page              |
| `phone_click`    | A phone number was tapped           |
| `quiz_start`     | A quiz was started                  |
| `quiz_step_view` | A quiz step was shown               |
| `quiz_answer`    | A quiz step was answered            |
| `lead_submit`    | The lead form was sent              |
| `form_submit`    | Another form on the page was sent   |
| `conversion`     | A conversion the page records       |

A `lead_submit` becomes a lead only when it carries the contact details the page asks for. So lead submits and unique leads can differ: see `queries.md`.

## Finding where a funnel loses visitors

1. **Pick the funnel.** `get_overview` for the window, then `run_report_query` with `rows: ["campaign"]` and `visitors`, `leads` and `cvr`, to see which campaign the person means and how it compares.
2. **Count each step.** `run_funnel` with `page_view`, `quiz_start` and `lead_submit`, filtered to that campaign, with `breakdown: "page"` when the campaign serves more than one page.
3. **Find the biggest drop.** Name the step where most visitors stop, with both counts.
4. **Look inside the quiz** when the drop is there: `run_report_query` with `rows: ["quizStep"]` and `quizStepViewVisitors` and `quizAnswerVisitors`, filtered to the quiz.
5. **Split by what differs.** `rows: ["device"]`, `["source"]` or `["splitVariant"]` often shows a drop that belongs to one kind of visitor.
6. **Explain the number that moved** with `inspect_metric`, and check `list_insights`: InsideFi may already have flagged it.
7. **Check the end works.** With the person's yes, `create_test_lead` sends a lead tagged TEST that reports leave out, and `list_leads` shows whether it arrived.

Say what you found as numbers with their window, and suggest what to look at next. Changes to pages and quizzes are made in the app: `find_api_route` gives the link. Campaigns and split tests can be changed from here, each live step after its check (`going-live.md`).

## Recipes with other connectors

The person may have other connectors in the same chat: an ad network, a CRM, a team chat. You carry the data between them; InsideFi's tools see only InsideFi.

**Ad spend against InsideFi's leads.** Ask the ad network for its total spend for the window, and for its account's time zone. Ask InsideFi for `leads` with `rows: ["campaign"]` for the same window. If the two time zones differ, say so before any number: a day cut at one midnight and a day cut at another hold different hours. Match the campaigns by the ad network's id, not by name: `get_campaign` gives each InsideFi campaign's keys, and `get_campaign_analytics` with `groupBy: ad_campaign` counts visits by the network's own campaign id (see `visitors.md`). If `keysMissing` says InsideFi holds no key, ask the person. With the person's yes, save the network's spend for those days with `set_campaign_spend`, then read the cost per lead from `get_campaign_analytics`: InsideFi works it out as spend over unique leads, and you repeat its number (the steps are in `going-live.md`). If nothing is to be saved (the connection may not, or the person says no), you may divide the one total by the other, showing both numbers, where each came from, and the window; for one network campaign id the lead number is lead submits, so say "per lead submit". If InsideFi already holds the spend (the `spend` column is filled), read `cpl` from InsideFi instead.

**Put a finished funnel on an ad network.** `check_campaign` with `for: launch`, show the person what it says, and with their yes `launch_campaign`. Then `get_campaign` gives the link and the tracking text: the ad uses them exactly as given. Create the ad paused in the network's own tool, and let the person switch it on: switching on an ad spends money.

**Some leads into a CRM, by hand.** `list_leads` with the person's filter, then `get_lead` for each one's contact details, then the CRM's own tool to add each contact. This is for a one-off list. Sending every new lead somewhere is a job for an integration in the app, not for a chat: `find_api_route` gives the link.

**A summary into a team channel.** `get_overview`, and `run_report_query` for the detail, then the chat tool's post. Use InsideFi's totals, not rows added up, and name the window and time zone in the post.
