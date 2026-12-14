# Going live

How to change what visitors see: launch and run campaigns, run split tests, and set a project's tracking. Every rule that keeps visitors safe is InsideFi's to enforce; this file says how to work with it.

## Check first, then act

A live change takes two calls. The first is a check: it changes nothing, and it answers what the change would do, right now, and a `checkToken`. The second is the change itself, with that `checkToken`.

1. **Run the check with exactly what the change will send.** The token covers the action, its whole input and the state the check read. One field different is a different change.
2. **Show the person what the check says**, in plain words: `changes` (what visitors will see), `checks` (a `block` stops it; a `warn` only tells), `alsoAffects` (other pages, campaigns, tests and ad networks it touches), `later` (what happens afterwards with no further call) and `cannotUndo`. `needs` says which scopes the change takes and whether this connection holds them.
3. **Send the change only after their yes**, with the `checkToken`, within `expiresInSeconds` (15 minutes).
4. **If anything moved in between**, the change is refused with `stale` and does nothing. `needs.checkWith` names the check to run again: run it, show the person what is new, and ask again.

A check token is not a permission: the level of this connection still decides. A connection that may only build drafts gets the check, but no token for a live change; the person does it in the app.

| Change                                   | Its check                                                                                        |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `launch_campaign`                        | `check_campaign` with `for: launch`                                                              |
| `set_campaign_status`                    | `check_campaign` with the same action, and a pause's `reason`                                    |
| `change_live_campaign`                   | `check_campaign` with `for: change` and the same fields                                          |
| `set_campaign_destinations`              | the same call with `dryRun: true`                                                                |
| `create_split_test`, `update_split_test` | the same call with `dryRun: true`                                                                |
| `set_split_test_status`                  | `get_split_test`, part `start_checks`, `for` the same action                                     |
| `declare_split_test_winner`              | `get_split_test`, part `start_checks`, `for: declare_winner`, the same `action` and `variantKey` |
| `set_project_tracking`                   | the same call with `dryRun: true`                                                                |

## After the change

The answer's `delivery` says whether visitors see it yet:

- `complete`: it is live. Say so.
- `pending`: it is saved and still being written, or it waits for a time or for a step. `waitingFor` says who: `us` (a job finishes it; nothing to do) or `you` (only the person can take the step). Say it is on its way, and check again later with the tool in `checkWith`.
- `failed`: it stopped, or it is overdue. Say what failed and what `needs` says to do.

## Campaigns

- An InsideFi campaign is a link and its pages. It is not the ad network's campaign.
- A launch needs its pages published already; it publishes nothing. After it, `get_campaign` gives the link and the tracking text to paste into the ad network, exactly as given.
- A pause keeps the link serving the first page: `linkServes` stays true. Only an archive stops the link, and a restore starts it again. Pausing InsideFi's campaign does not pause the ad: ad money is spent in the ad network.
- `change_live_campaign` reroutes a launched campaign's link at once (a page swap), or sets a start or end time, or what the link shows after its end. It needs the campaign's `version` as read.
- `set_campaign_destinations` decides which ad networks get the campaign's next leads, and which lead fields leave InsideFi. It is always live.
- `create_campaign` and `update_campaign` change what visitors do not see; they take no check.

## Split tests

- An A/B test publishes a copy of its page for each variant at a new public address, as soon as it is created, whenever the page has a published version. The check names each copy and its address.
- On a running test, a change to shares, variants, targeting, goal or statistics opens a new run at once.
- An archive takes a draft's copies off their addresses and cannot be undone. A running or paused test is ended first.
- A promote republishes the control page with the winner's content; a restart cannot undo it. Promoting against the numbers is a person's call, in the app.

## Spend

`set_campaign_spend` changes what InsideFi's reports count as spend. It spends nothing.

1. Ask the ad network for the day's spend and its account's time zone. Take the total it gives.
2. Match on the ad network's campaign id: `get_campaign_analytics` with `groupBy: ad_campaign` (see `visitors.md`). If InsideFi's campaign took visits from more than one network campaign, ask the person which spend belongs.
3. If the two time zones differ, say so before any number.
4. With the person's yes, save each day with its own amount. A day cut in another zone than the workspace's is refused until `acceptTimeZone` is true; a day someone else entered is refused with that value, who entered it and its `updatedAt`, and goes through only with `replaces` set to that `updatedAt`. Ask the person each time.
5. Read the cost per lead from `get_campaign_analytics` and repeat InsideFi's number: `costPerUniqueLead` is spend over unique leads.

Spend InsideFi pulls itself (Meta, Google) cannot be saved by hand: the save is refused. Mapping the ad-account unit (`mapUnit`) is how that spend counts for a campaign.

## Tracking

`set_project_tracking` changes the pixels and switches every live page of the project loads, within about a minute and with no publish. Send only the fields to change: the tool keeps the rest as stored, and `null` clears one id. Custom code is not changed by this tool; a person edits it in the app. `dryRun: true` with no fields answers the tracking as it is now and whether it has reached visitors.
